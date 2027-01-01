# AlifeGuard Architecture

AlifeGuard guards A-Life performance and stability in STALKER Anomaly.
It keeps the online entity count under a configurable threshold by releasing the surplus NPCs, which deletes them from A-Life, and it bounds NPC item inventories against the engine's alife-ID cap.
It is squad-aware. It thins squad members before touching commanders, and spreads removals evenly across factions and mutant types through round-robin. Hysteresis prevents oscillation.
Releases are frame-spread, 1 per frame through xslice, to bound the per-frame work of `safe_release_manager` and keep cleanup smooth.

Built on xlibs (xsquad, xcreature, xslice, xprofiler, xtable, xlog, xinventory, xsmart, xtime).

Runtime split into five modules. **ag_online_guard** does online culling and **ag_offline_guard** does offline density culling.
**ag_smart_sanitizer** keeps respawn-counter hygiene, and **ag_inventory_guard** bounds NPC item inventories. **ag_queue** is the online guard's pure release-queue strategy.
File and MCM-tab names share one vocabulary: Online Guard, Offline Guard, Smart Sanitizer, Inventory Guard.

AlifeGuard owns all release work for entities and items, and repairs alife state.

---

## Invariants

- **No steady-state per-frame work.** Ongoing work runs on a throttled interval or a discrete engine event (hit, shot, spawn, option change). It never runs continuously every frame.
  A per-frame callback (`npc_on_update`) is only a carrier that throttles before doing anything, and we never put our code on a path the engine runs every frame, such as a visibility or fire functor.
  Frame-spreading a bounded one-off batch (xslice, 1 item per frame) to avoid a single-frame spike is the one allowed use of the frame.
  It completes and stops. Full rule: `doc/standards/stalker-code-standard.md`, Performance.
- **Performance first.** Performance is the top priority and outranks features.
  A feature that cannot meet the budget moves its cost into the engine where the engine can carry it, otherwise we rework or remove it. It is never kept at the cost of the budget.
  Only correctness and "never break base gameplay" rank above it. See `doc/standards/stalker-code-standard.md`, Performance.
- **Use the engine, don't work around it.** Every capability comes from the engine and the Anomaly layer first, always through xlibs.
  Our own code enters only where stock behavior falls short.
  It escalates from a nudge to a correction. We fix a defect in the engine or a performance cost in the engine, seam first. A full-file override is the last resort.
  Never reimplement in script what the engine already does. See `doc/standards/stalker-code-standard.md`, Engine use.

---

## Pipeline

One cycle per `check_interval` (default 30s). Two phases: synchronous collection (frame 0), frame-spread release (frames 1-N).

```
actor_on_update (every frame)
  |-- guard: cfg.enabled, db.actor, xslice not active, grace period, interval
  |
  v
FRAME 0: _collect_online
  |-- xcreature.iterate_online() -> _collect_entity per obj
  |     classify (stalker/mutant/skip)
  |     distance_to_sqr from actor
  |     resolve squad via alife_object(id) -> se_obj.group_id -> alife_object(group_id)
  |     group into squad records: commander, removable members, category
  |     orphans (no squad) -> separate list
  |
  |-- if total > max:
  |     target = max - buffer (hysteresis)
  |     _build_release_queue(squads, orphans, total - target)
  |       _categorize_squads -> 4 tiers
  |       _sort_categories -> farthest first per category
  |       _round_robin_fill -> interleave categories
  |
  v
FRAMES 1..N: xslice "ag_despawn", step=1
  |-- per frame: safe_release(entity_id) -> alife_release
  |-- on_done: log summary, PDA notification
```

---

## Squad-Aware Culling

### Why

A per-NPC release by distance destroys entire squads. `alife_release_id(npc)` routes through `_g.script:alife_release` -> `squad:remove_npc(id, true)`.
When `npc_count()` hits 0 the squad is deleted and `already_spawned` is decremented. The originating smart terrain then gets a free respawn slot.
This creates a feedback loop. AG culls, the smart terrain respawns, and AG culls again.

### How

Collection groups entities by squad. Each squad record tracks:

| Field | Source | Purpose |
|---|---|---|
| commander_id | `squad:commander_id()` | Lowest member ID in engine's `m_members` (associative_vector) |
| protected | `xsquad.is_protected()` | Squad-level protection (story, trader, task giver, quest target, companion, bounty/hostage) |
| scripted | `xsquad.is_scripted()` | Has scripted_target, action_condlist, or random_targets |
| category | `squad.player_id` | Faction or mutant type (0 luabind, Lua field) |
| removable | collected | Non-commander, non-protected members eligible for release |

A live commander means the squad survives. `already_spawned` stays unchanged. All spawn paths stay blocked:

| Spawn path | Gate | Blocked by lone commander? |
|---|---|---|
| `try_respawn` | `already_spawned[section].num < max_respawn_count` | Yes - counter not decremented |
| Faction-war spawn | `squad_count(smart, faction) < totalSize` | Yes - squad still in SIMBOARD.squads |
| Respawn-pool spawn | Via try_respawn gates | Yes |
| SIMBOARD routing | `population >= max_population` | Yes - squad still assigned |

---

## Protection

Two layers. Squad-level first, per-member fallback for named NPCs.

### Squad-level: xsquad.is_protected

`xsquad.is_companion` is checked first and always protects, ungated by `check_tasks`. A recruited companion is never culled by either guard.
Then a single `is_protected` call per squad checks, in order:

1. **Permanent** (cached, session lifetime): story_id, trader, named NPC commander, empty squad
2. **Active role** (dynamic, if `check_tasks` enabled): task_giver, companion
3. **Task target** (dynamic, if `check_tasks` enabled): task_squads hash + current_target objective id (squad or any member) + member bounty/hostage
4. **Scripted** (if `protect_scripted` on, default): scripted_target, action_condlist, or random_targets. Protects any script-steered squad (outpost services, chase targets, mod-spawned guards).

Protected results are cached with a TTL (120s, positive-only), and uncached squads always get a live check.
False negatives are impossible, and false positives are harmless. The squad stays online slightly longer and clears on TTL expiry. The cache clears on an MCM config change.

`is_scripted` is a protection check only when `protect_scripted` is on, the default. A scripted squad is then never culled by either guard.
Turned off, scripted squads become cullable again, deprioritized to tier 2 or 4 (see Priority Tiers). Unscripted squads then go first.

### Per-member: xcreature.is_unscriptable

After the squad-level check passes, each non-commander member is checked individually. This catches named NPCs (traders, mechanics, guides) who are not the squad commander.
It uses a weak-key cache for the session lifetime and costs 0 luabind on a hit.
A member carrying the `dont_release` save flag is kept too, online and offline: a task or another mod sets it on an NPC it tracks, and vanilla's body releaser honors it (`release_body_manager.script:105`). The read is `se_load_var`, a pure Lua table lookup.

---

## Priority Tiers (ag_queue)

Entities are sorted into 4 tiers. Each tier is exhausted before the next is touched.

| Tier | Contents | Rationale |
|---|---|---|
| 1 | Non-commander members from unscripted squads + orphans | No mod dependency, expendable |
| 2 | Non-commander members from scripted squads | Some mod set scripted_target, but members are expendable |
| 3 | Commanders from unscripted squads | Kills the squad, opens respawn slot |
| 4 | Commanders from scripted squads | Last resort: kills a mod-controlled squad |

Most cycles never leave tier 1. Heavy load reaches tier 2. Tiers 3 and 4 are edge cases, with more lone-commander squads online than the max.
With `protect_scripted` on, the default, scripted squads are protected and never reach tiers 2 or 4. Those tiers apply only when it is off.

---

## Round-Robin Fairness (ag_queue)

Within each tier, entities are grouped by category (`squad.player_id`: "bandit", "duty", "monster_predatory_day", etc.). Orphans form their own category.

Each category's entries are sorted farthest-first (or shuffled if `prioritize_distant` is off). The queue is built by cycling through categories, taking 1 entity per category per round.

```
Round 1: bandit(far) -1 | duty(far) -1 | boar(far) -1 | snork(far) -1
Round 2: bandit(far) -1 | duty(far) -1 | boar(far) -1 | snork(far) -1
...until target reached or all categories exhausted
```

Categories with fewer members exhaust first and are skipped in subsequent rounds. Large populations lose more in absolute numbers but less per-capita.

---

## Hysteresis

Hysteresis prevents oscillation between cull cycles.

- **Trigger**: `total > max` (e.g., 121 > 120)
- **Target**: `max - buffer` (e.g., 120 - 10 = 110)
- **Next trigger**: not until `total > max` again

Without hysteresis: cull to 80, 2 NPCs respawn, cull again next cycle. With buffer=10: cull to 70, population rises to 78, no cull. Only triggers when it crosses 81 again.

---

## Frame-Spread Release

xslice (xlibs) processes the release queue at 1 entity per frame through `AddUniqueCall`. This is cooperative time-slicing on X-Ray's single Lua thread, not multithreading.

Why 1 per frame: `safe_release_manager` (Alundaio, `safe_release_manager.script:4-7`) handles the binder-still-alive race between `release` and `net_destroy`.
It defers each entity's actual release across several frames.
It calls `set_switch_online(false)`, `set_switch_offline(true)`, and `switch_offline()`, then releases the server object once the binder is gone.
It drains its `objects_to_release` dict through `AddUniqueCall` once per frame and walks all pending entries on each pass.
A synchronous N-entity release loop pushes N entries in one frame, so every later drain pass does N `switch_offline` calls until the binders finish.
xslice's 1-per-frame pacing keeps `objects_to_release` at depth 1, so per-frame cost stays flat.
Intra-slice deaths fail the `alife_object(id)` verify and are skipped at no cost.

Release path per entity:
```
safe_release(id)
  -> alife_object(id)       -- verify exists (1 luabind medium)
  -> alife_release(se)      -- _g.script routes to squad:remove_npc(id, true)
    -> smart:unregister_npc(squad)
    -> squad:unregister_member(id)
    -> safe_release_manager.release(se_obj)
    -> if npc_count > 0: squad:refresh() (commander auto-promotes, map marker updates)
    -> if npc_count == 0: full squad cleanup, on_unregister, already_spawned decrement
```

Stale entity IDs (entity died between collection and release): `alife_object(id)` returns nil, `safe_release` returns false, entity skipped.

---

## Smart Sanitizer (ag_smart_sanitizer)

### Why

`smart.already_spawned[k].num` underflows when more than one release path decrements the counter.
The source is engine `sim_squad_scripted.script:1028` (squad on_unregister) racing with external despawners, such as Grok's `grok_dynamic_despawner.script:289` calling `alife_release`.
Two consequences:

1. A lost count at save. STATE_Write writes `num` as u8 (`smart_terrain.script:958`), and `w_stpk` writes 0 for a negative value and logs `CRITICAL ERROR: write u8 (-1)` (`utils_data.script:806-812`).
   The save completes (library `anomaly/internals/smart-terrain.md`), and the load leaves the counter at 0 below the squads still alive.
2. Infinite spawn. Respawn gate at `smart_terrain.script:1696` reads `max > num`. Negative `num` makes the comparison always true, so the smart spawns every cycle without bound.

### How

A periodic pass first builds a live-count map, then repairs three invariant violations on each entry of every `smart.already_spawned`.

The live count `live[respawn_point_id][prop]` is one walk over `xsquad.iterate_squads()`, counting squads by their `respawn_point_id` and `respawn_point_prop_section`.
That pair identifies exactly the squads `already_spawned[prop].num` is meant to count, set by `try_respawn` in `smart_terrain.script` and never cleared.
It is saved across reload, so it is the counter's intended value for a corrupt entry.

| Case | Detection | Fix |
|---|---|---|
| A | `type(v) ~= "table"` | `smart.already_spawned[k] = { num = live }` |
| B | `type(v.num) ~= "number"` | `v.num = live` |
| C | `v.num < 0` | `v.num = live` |

The repair target is the live count, not 0.
Clamp-to-0 leaves the remaining stragglers to decrement below 0 again on their next death, so the same smart re-corrupts every few minutes.
The true count lets those stragglers decrement cleanly to 0.
Healthy positive counts are never touched (conservative scope).
A foreign mod that tags a squad with a `respawn_point_id` the engine never counted must not drive the sanitizer to inflate a counter and suppress legitimate respawns.
The `(live=N)` suffix on each `[SANITIZE]` warn line records stored value, repair target, and the live count behind it, so a drift report names the key and its magnitude.

Hooks:
- `actor_on_reinit` fires after STATE_Read (data live) and before `bind_stalker.script:200` runs `set_objects_per_update(65534)` (engine load burst).
  It cleans corrupted save data before `try_respawn` reads it.
- `actor_on_update` interval gate fires every 300 seconds during play, catching mid-session corruption from misbehaving mods still installed.
  It runs on the Smart Sanitizer's own toggle, independent of the Online Guard's `enabled` flag, so disabling population culling never leaves save-CTD counters unclamped.

### Cost

A pure Lua walk with 0 luabind in the inner loop, plus one `xsquad.iterate_squads()` pass that resolves each squad server entity once to tally the live counts. `smart:name()` is lazy, called once per smart only if a fix fires on that smart.
It stays sub-millisecond for 50-200 smarts in a healthy save with no fixes. The worst case, every smart corrupted across 200 smarts, is about 2ms.

---

## Offline Guard (ag_offline_guard)

### Why

`_collect_online` sees only online entities.
An offline hub on another level can accumulate dozens of squads that all come online at once on fast-travel, spiking well past `max` before the online guard's first cycle.
The Offline Guard measures offline density per region and shaves badly crowded regions to the online ceiling before the player arrives.

### Scan

The scan runs on a time-event (`CreateTimeEvent`/`ResetTimeEvent`, no per-frame carrier), `density_interval` seconds apart.
Each pass bins 25 squads from a `xsquad.collect_squad_ids` snapshot through a circular cursor. A full pass spreads across passes at constant cost regardless of total squad count.

Per squad, it skips online, empty, and actor-level squads, then bins `squad:npc_count()` into a cell keyed `level_id:floor(x/D):floor(z/D)` with `D = sim:switch_distance()`.
The squad's own `position` and `m_game_vertex_id` are used directly.
Offline, the engine moves the group and syncs every member's position from it (`CSE_ALifeOnlineOfflineGroup::update`, alife_online_offline_group.cpp:73-87).
The group fields are then the bodies' physical position.
A `[DENSITY]` line is logged at DEBUG per completed pass.

### Cull

At pass end, cells with `count > density_trigger` on non-actor levels are thinned by `count - density_target` members.
A third gate `count > #squads` requires at least one removable non-commander body. The drain keeps every commander, so a cell already at its one-per-squad floor can never drop under trigger.
Without this gate it re-flags every pass and drains to release nothing, which is offline hysteresis.
The synchronous step is only a pure-Lua work list. Each over-trigger cell contributes a shared budget table (`count - target`) and one `{squad_id, budget}` item per squad, with no luabind.
All squad resolution, protection, and release is deferred into the shared xslice `"ag_despawn"` job, one squad per frame.
No single frame examines more than one squad, so the build stays flat regardless of cull size.

Per squad in its frame it resolves fresh. It skips squads that are gone, online, lone, or protected (`xsquad.is_protected`).
It then releases its non-commander members down to the cell budget. Commanders are never queued.
Per-member protection uses `xcreature.is_unscriptable_se`, the offline-safe variant of the online path's `is_unscriptable`.
That variant reads the story-id registry, the `xdata.unscriptable_npcs` section hash, and the squad story-id, everything the online check reads except the game-object-only companion flag.
Task-giver and bounty/hostage protection is squad-level through `is_protected`, gated by the offline guard's own `density_check_tasks`.

No round-robin across factions, which would need the whole member set built at once and defeat frame-spreading.
It is unnecessary offline. Every squad keeps its commander and survives. No faction is wiped, and nothing needs spreading.
Cells are processed in scan order. The `xslice.is_active` guard means the offline and online culls never run despawn jobs concurrently.
A cull that outlasts the next scan pass defers the next cull until it finishes.

The offline guard is decoupled from the online guard.
`density_trigger` (when a region is overcrowded) and `density_target` (what to thin it to) are absolute body counts, not derived from the online `max`.
Target can go as low as 0 to strip a region to lone commanders, so offline can be culled harder than the online cap if wanted.
A target above the trigger is clamped to the trigger. The offline pass reads none of the online guard's keys.

### Release path (offline)

The squad is resolved fresh in its own drain frame, so member id and commander id are current, with no build/drain staleness window.
The squad could have gone online, dissolved, or lost its commander between the pass end and this frame, all caught by the fresh `_cull_squad` resolve.
Per member, skip if it is the commander, gone, online, or named/story (`is_unscriptable_se`). Then, in order:

1. `smart:unregister_npc(se)` with the NPC when `smart_terrain_id() ~= 65535`.
   This clears the smart's `npc_info[npc_id]` and `arriving_npc[npc_id]` by the correct key and sets `m_smart_terrain_id = 0xffff`.
   Vanilla `remove_npc` passes the squad instead (`sim_squad_scripted.script:445-455`), a call keyed on the squad id that clears nothing of the NPC's.
   The NPC's own entry still clears when the release completes, in `se_stalker:on_unregister()` / `se_monster:on_unregister()` (`se_stalker.script:104-118`, `se_monster.script:83-93`), so the explicit call only clears it a few frames earlier.
2. `alife_release(se)` routes to `squad:remove_npc(id, true)`. `unregister_member` detaches the engine-side member pointer before `safe_release_manager` destroys the entity.
   Offline entities have no binder, so the release completes on the manager's next pass.

A squad's surplus members release together in its one frame, bounded by squad size at about 9 max, all offline so no `switch_offline` dance and no binder wait.
One squad per frame keeps per-frame work bounded and the synchronous build off the hot path.

Direct `alife():release()` on a squad member is forbidden.
The group's `update()` writes through raw `m_members` pointers and the engine has no member auto-detach on release (use-after-free).

A kept commander keeps `npc_count() > 0`, so `remove_npc` never reaches its squad-deletion branch.
The squad stays in SIMBOARD, `already_spawned` stays untouched, and there is no respawn feedback.

---

## Performance

### Collection (frame 0, synchronous)

| Operation | Cost per entity | Notes |
|---|---|---|
| IsStalker/IsMonster | 1 luabind trivial | Runs first for every online object; non-creatures stop here |
| alive(), position() | 2 luabind trivial | Creatures only |
| distance_to_sqr | 1 luabind trivial | Squared distances, no sqrt |
| alife_object(id) | 1 luabind medium | For group_id lookup |
| se_obj.group_id | 1 luabind trivial | def_readonly on CSE_ALifeMonsterAbstract |
| alife_object(group_id) | 1 luabind medium | Squad resolution (skip if 65535) |
| xcreature.is_unscriptable | 0 luabind (cached) | Weak-key, session lifetime |
| xsquad.is_protected | 0 luabind (TTL cached) | Per squad, not per member |
| obj:section() | 1 luabind heavy | Per collected entry, stored for the release-time id-recycle check |

Total: ~8 luabind per creature, ~1-6 per squad, 1 per non-creature.
The walk covers every online object with a script binder, from `db.storage` (`xcreature.iterate_online()`), not the full `gameobjects_registry`.
On anomaly-pc (2026-11-24) that was 474 objects against 1591 in the registry, and every creature is in it through its binder's `db.add_obj`. Most of the 474 are not creatures (physics objects, restrictors, anomalies), so classifying before the `alife_object` call saves that call on each.

### Why the all-objects walk, not a creature-only iterator

A creature-only walk is tempting. Stalkers are free from `db.OnlineStalkers`, so only monsters would need tracking.
Monsters have no engine-maintained list, so it needs a script-maintained online-monster set, and that set has no reliable removal.
Neither `monster_on_net_destroy` nor `server_entity_on_unregister` fires on the guard's own script cull, so it accumulates ids of already-deleted monsters without bound.
Under load `skipped` reached 117 with the monsters confirmed deleted.
The saving is one sub-2ms frame every 10-30s, already inside budget. A stateless walk holds no state between cycles and cannot leak, which is worth more than that.

### Release (frames 1-N)

2 luabind per frame (alife_object verify + alife_release call). ~0.05ms per release. 30 excess entities = 30 frames = 0.5s at 60fps.

### Benchmarks

Playtested: Army Warehouses, 83 online, threshold 50, 33 removed across 40 frames. Per-release 0.05ms avg. No stutter.

---

## Inventory Guard

The goal is to let the player keep vanilla NPC corpse looting enabled.
Vanilla looting pays two costs over long sessions. First, jackpot bodies, where one stalker carries a vendor run of gear.
Second, creep toward the engine's 65535 alife-ID cap as every looted item consumes one ID (vanilla Anomaly warns at 64000 through `alife_on_limit`).
Anti-loot addons (NPC Stop Looting Dead Bodies, Weapons Drop on Bodies, BoltBeGone) sidestep both by blocking or rewriting the loot path.
Inventory Guard bounds hoarding at the source, so anti-loot addons are no longer needed.

A periodic scanner over online stalkers walks the online set in small batches and trims one NPC per frame.
It rescans each NPC at most twice per game-day (default 12 game-hour cooldown). Scope is random long-lived stalkers (gulag survivors, generic patrols).
Companions, story NPCs, and named characters are filtered at the scheduler through `xcreature.is_unscriptable`.
Service NPCs (traders, mechanics, medics, barmen), including dynamically spawned ones, are detected through `xsmart.get_npc_roles` and skipped.
Their stock is trade stock managed by the trade flow. Neither reaches `apply_policy`.

### Why scanner, not death-time hook

A death-time hook (wrapping `death_manager.keep_item`) only runs when an NPC dies. Three failure modes are missed:

1. **Long-lived NPCs never trim**. The population that survives is the population that hoards.
   Hundreds of random online stalkers (gulag survivors, generic patrols) keep looting corpses they walk over and never die.
   Death-time only catches NPCs that die, so the survivors drive save bloat and steady performance drag indefinitely.
   Companions, story NPCs, and named characters are filtered at the scheduler through `xcreature.is_unscriptable`.
   Service NPCs are skipped by role (`xsmart.get_npc_roles`), so the hoarding problem `apply_policy` addresses is the random long-lived population only.
2. **Save bloat accumulates between deaths**. Every looted item is a server object persisted in the save. Long sessions accumulate without bound.
   Continuous trim bounds live state and does not wait for the death event.
3. **Bursty performance**. N deaths in a firefight = N trims in the same frame as the corpse spawn. xslice spreads the trim cost across frames.

The engine `utils_item.is_overweight(npc)` self-limit at `xr_corpse_detection.script:421` caps live hoarding by weight, around 50kg.
The cap is generous, so NPCs accumulate plenty before hitting it.

### Pipeline

```
TICK (every 30 wall-seconds via actor_on_update)
  |
  v
_start_cycle()
  - if not enabled_inventory: return
  - if xslice.is_active("ag_inventory_guard_scan"): return
  - now = xtime.get_game_sec()
  - eligible = [ npc_id for id, npc in xcreature.iterate_online()
                 if now - _last_scan_game_sec[npc_id] >= scan_cooldown_h * 3600   (never scanned = -inf, always passes)
                    and IsStalker(npc) and npc:alive()
                    and xsmart.get_npc_roles(npc) empty        (service NPCs skipped, hub traders fail IsStalker)
                    and not xcreature.is_unscriptable(npc)      (companions / story / named skipped)
                    and xobject.get_se(id) ]                    (last, so online items never pay the bridge call)
  - sort eligible by oldest scan first
  - picks = all eligible (xslice paces the actual trim at NPCS_PER_FRAME = 1)
  - if #picks == 0: return
  - cycle_id += 1; open xprofiler
  - xslice.start("ag_inventory_guard_scan", picks, { step = NPCS_PER_FRAME, func = _run_npc, on_done = _on_cycle_done })

FRAME (each frame while queue active)
  |
  v
_run_npc(npc_id)
  - npc = xobject.get_go(npc_id)
  - if not npc or not npc:alive(): return true  (drain; went offline)
  - r = apply_policy(npc)
  - if r.released == 0: _last_scan_game_sec[npc_id] = xtime.get_game_sec()   (a capped visit stays eligible)
  - cycle counters += r
  - return true  (drain)

CYCLE END
  |
  v
_on_cycle_done()
  - log [SCAN] cycle summary (cycle_id, visited, released, dt_ms)
```

The scanner's xslice queue (`ag_inventory_guard_scan`) is independent of the despawn job (`ag_despawn`). xslice queues are keyed by name and run concurrently without contention.

### Public API

| Function | Purpose | Returns |
|---|---|---|
| `apply_policy(npc, opts)` | Apply inventory policy to one NPC. opts: `{ dry_run }`. Cooldown table NOT touched. One walk up to `MAX_SCAN_ITEMS` (400), at most `MAX_RELEASES` (25) releases. | `{ released, released_by_category, dt_ms }` |

Probes, MCM "trim now" buttons, and console diagnostics call `apply_policy` directly without scheduler involvement.

### Traders skipped

Service NPCs (traders, mechanics, medics, barmen) are detected by section, community, or clsid through `xsmart.get_npc_roles`.
Hub traders also fail the `IsStalker` admit by `script_trader` clsid. They are skipped entirely at the scheduler.
Their inventory is trade stock, already bounded by the trade flow.
The engine destroys a trader's unslotted stock at each restock (`CInventoryOwner::buy_supplies` -> `CPurchaseList::process` -> `sell_useless_items`).
The Trader Destockifier caps weapon, outfit, and helmet count per trader on every trade-open.
A stalker-policy trim would gut a trader's shelf, so the guard never touches one.

### Frame-cost cap

An item in the walk costs a few microseconds, and each release is one engine call.
`apply_policy` counts the whole bag and caps the releases.
- One `xinventory.collect_surplus` walk counts every item up to `MAX_SCAN_ITEMS` (400), a bound only a broken inventory reaches.
- `on_surplus` returns true after `MAX_RELEASES` (25) releases, and `collect_surplus` stops there.
- `_run_npc` stamps the cooldown only when a visit released nothing. A visit that hit the release budget leaves the NPC eligible, and the next cycle carries on until he sits at policy.

A full count keeps the counts true. New items append to the end of the walk, and a window over the first items never sees the loot behind them.
A stalker carrying more than `HOARD_WARN_ITEMS` (100) items, past every policy cap together plus equipped and untouchable items, logs one `[HOARD]` warning per session.
Truncation at `MAX_SCAN_ITEMS` logs as `capped=true` on the `[VISIT]` line at DEBUG. A cap only ever under-releases, and never touches a legitimate item.

### Policy

Policy values live in `gamedata/configs/alifeguard/ag_inventory_policy.ltx` (DLTX-overridable).
A single uniform block `[ag_inventory_policy]` holds single-value `<category> = <max>` rows, loaded once at on_game_start through `xinventory.load_policy`.
It is applied per-NPC through one `xinventory.collect_surplus` walk that counts and releases in the same pass (`on_surplus` calls `xinventory.release_item`).
The walk and the releases are bounded (see Frame-cost cap).

| Category | max | Effect |
|---|---|---|
| ammo_slot_3_t1, ammo_slot_3_t2 | 45 (rounds) | NPC keeps 3 boxes of rifle ammo per tier |
| ammo_slot_2_t1, ammo_slot_2_t2 | 48 (rounds) | NPC keeps 3 boxes of pistol ammo per tier |
| ammo_not_equipped | 0 | Always release mismatched ammo |
| grenade | 3 | Hand grenade buffer |
| grenade_smoke | 0 | Culled entirely. NPCs throwing smoke crash current exes |
| grenade_ammo | 3 | Launcher rounds (vog-25, og-7b, m209) |
| medkit, bandage | 5 | Self-heal supply, at the trade-veteran max so trade-acquired bandages survive between visits |
| food | 5 | Spare consumables |
| antirad, stim, pill | 3 | Niche consumables |
| drink | 3 | NPCs rarely benefit |
| weapon | 1 | One spare for trading (equipped pre-filtered) |
| outfit, helmet, device | 1 | One spare each (equipped pre-filtered) |
| attachment_slot_2, attachment_slot_3 | 1 | A loose attachment that fits the stalker's own pistol / rifle now (xlibs `resolve_attachment_category`), kept apart from the spares |
| attachment | 2 | Spare loose scopes, silencers, launchers. A mounted one is a weapon flag, never counted |
| artefact, crafting | 3 | Harvested artefacts / tools-parts-upgrades for traders |
| other | 3 | Fallthrough sentinel, a small cap to bound unknown items |

`money` (kind=i_money pickups) is intentionally absent from the LTX.
Cull's `on_surplus` is `release_item`, which destroys. A no-rule-means-keep gap is the safe default here, so money piles are never destroyed.

Ammo categories count in ROUNDS (the sum of `ammo_get_count` per stack through `xinventory.classify`), and other categories count in items.
Untouchables (quest, anim, blacklisted) and equipped items are pre-filtered by `xinventory.get_category`.
Three runtime per-item untouchable checks also gate through xinventory: `get_object_story_id` items and actor-given companion items (`axr_companions.is_assigned_item`).
The third is player-strapped weapons (`se_load_var "strapped_item"`). None of these reach the policy.

Companions, story characters, and named NPCs are filtered at the scheduler through `xcreature.is_unscriptable(obj)`.
Service NPCs (traders, mechanics, medics, barmen, including dynamically spawned ones) are detected through `xsmart.get_npc_roles(obj)` and skipped, since their stock is trade-flow-managed.
Neither reaches `apply_policy`. The policy only sees random extras whose identities no script depends on.

### State

| State | Purpose |
|---|---|
| `_last_scan_game_sec[npc_id]` | game-second of last visit. Persists for the session only. On game load every NPC is eligible. Stale ids harmless: the engine recycles freed server ids within a session, but `_on_npc_net_destroy` prunes the row when an NPC despawns, so a recycled id starts fresh. |
| `_cycle_id`, `_cycle_visited`, `_cycle_released`, `_cycle_timer` | per-cycle counters. Reset in `_start_cycle`. |
| `_last_update`, `_dbg` | wall-clock gate (os.clock), debug-level mirror. |

No persistence. The cooldown table is not saved, so on game load every NPC is fresh and the first round of cycles trims everyone, then steady-state takes over.

### Prerequisites and conflicts

| Mod / setting | Interaction |
|---|---|
| Vanilla NPC corpse looting enabled | Required. Inventory Guard bounds vanilla looting at the source. With looting disabled the scanner runs but finds nothing to release. |
| Anti-loot addons (`311- NPC Stop Looting Dead Bodies`, `BoltBeGone`, equivalents) | Anti-loot addons Inventory Guard replaces. Disable. They were created to work around two costs of vanilla looting (jackpot kills, 65k alife-ID cap) by blocking or rewriting the corpse-loot path. Inventory Guard bounds the cause, so the workarounds are no longer needed. |
| Jabbers' "Weapons Drop on bodies" 134 | No conflict. They patch `death_manager.keep_item` and we do not touch that seam. The scanner releases from online inventories, and their wrap fires at death on whatever the scanner left behind. |
| Ish's BoltBeGone in Nitpicker's Modpack 124 | Same as Jabbers'. No conflict. |
| Unscriptable NPCs (`xcreature.is_unscriptable`) | Skipped at scheduler level for the trim pass. Covers story characters (Strider, Magpie, Sidorovich) via engine story_id, companions via `npcx_is_companion` info-portion, named NPCs (traders, medics, mechanics, guides, guards, bodyguards, leaders, quest-givers) via `xdata.unscriptable_npcs`, and members of story squads. These NPCs have scripted identities the rest of the game depends on, so trimming their inventories risks breaking quest scripts. Service NPCs (`xsmart.get_npc_roles` non-empty) are rejected by their own gate before this one: their stock is trade stock managed by the trade flow, never trimmed. |
| Untouchables (`xinventory.get_section_category(sec) == "untouchable"`) | Never released regardless of category. Covers quest items (`quest_item=1` or `kind=i_quest`), animation props (`anim_item=1`), and sections in `xr_corpse_detection.ltx [ignore_sections]`. Resolved once per section by xinventory and cached. |

### Offline cleaner

Vanilla `release_npc_inventory.script` cleans stalkers the scanner never sees. On the first update after a save load, every 3 game days or at once when `alife_on_limit()` (`:17-36`), it walks every stalker squad off the actor's level and calls `clean_npc_inv` on each member (`:44-62`).
`clean_npc_inv` releases every item but quest, anim, story-id, weapon, ammo, grenade and artefact items, then cuts ammo to one box per section (`:66-97`). A test kit of 32 items on an off-level squad came out at 10, every medkit, bandage, food, drink and antirad gone.

The Offline cleaner setting decorates that function. `_register_offline_cleaner` captures `release_npc_inventory.clean_npc_inv` at `on_game_start`, checks it is a function, and installs `_apply_offline_cleaner` in its slot, the capture-check-replace shape of AlifeTactics `at_jam`.
Vanilla's pass calls `clean_npc_inv` by bare name (`:58`), and a bare name resolves through the module table, since X-Ray runs every script under `setfenv(1, <namespace table>)` (`script_storage.cpp`, file header). That pass is the only caller in Anomaly, the overlay, and the GAMMA, ZONA and EFP mod lists.

- `vanilla` (default) calls the captured original unchanged.
- `alifeguard` queues the stalker's id instead. The next frame `_on_actor_update` hands the queue to xslice `ag_inventory_guard_offline`, one stalker per frame, since xslice fixes a queue's length at start and vanilla's pass calls the wrapper for every stalker inside one frame.
  `_apply_offline_policy` resolves the stalker fresh (gone, online or dead returns), walks `alife():get_children` and counts each item under its key in `[ag_inventory_policy_offline]`, releasing every item past its cap through `xinventory.release_item_id`, at most `MAX_RELEASES` per stalker.
  It then calls vanilla's `item_weapon.remove_extra_ammo`, which keeps one ammo box per section. Weapons, outfits, helmets, ammo, money, quest items and story-id items are never counted, since an offline server object shows no equipped slot.
  A hoarder carrying more than `HOARD_ITEMS` (100) and no quest or story-id item, vanilla's body-release rule (`release_body_manager.script:100`), goes to `ag_offline_guard.release_hoarder` first, the offline cull's own path: `_find_cullable_squad` refuses a lone, online, companion or protected squad, and `_release_offline_member` refuses the commander and a named NPC, then detaches him from his smart and releases him.
  Releasing a stalker releases his bag with him (`alife_simulator_base.cpp`, children first). A kept hoarder, such as a commander, is trimmed like any other stalker, 25 items per visit.
- `off` returns before it.
- A critical ID count (below) runs vanilla's emergency clean under every choice. Off also skips the ammo cut, which runs inside `clean_npc_inv`.
- `_is_id_pressure` reads the tier once per frame, keyed by `time_global()`. On an exe without `object_count` it falls back to `alife_on_limit()`, which on the modded exes walks every server object once past 64000 (`_g_patches.script`).
- The setting is read live on every call and is independent of `enabled_inventory`. Vanilla keeps writing `next_clean` under every choice, so switching resumes on its schedule.
  A level change or save load reloads Lua and drops a queue not yet drained; those stalkers wait for vanilla's next pass.

### ID budget

`xobject.get_id_tier()` reads the alife object count in O(1) and names its tier: normal below 50000, pressure from 50000, critical from 58000, nil on an exe without `object_count`.
- Pressure and critical set the scan cooldown to 0 for the cycle (`_get_cycle_cooldown_sec`), so every online stalker is trimmed each 30 s cycle until he sits at policy.
  A census under the AlifePlus test driver (2026-11-30) grew the count from 25,434 to 31,854 in 15 minutes, with stalkers near the player reaching 200 items while they sat on the 12 game-hour cooldown.
- Critical runs vanilla's offline clean under every Offline cleaner choice, and sends one PDA warning per session (`st_ag_id_critical`), independent of the cleanup `pda` toggle.
- The tier is read once per scan cycle and once per frame inside vanilla's single-frame pass, never on its own timer.

### Performance (Inventory Guard)

| Operation | Cost |
|---|---|
| `_start_cycle`, eligible-set walk | O(N online), N ~500 objects with a script binder (`db.storage`), mostly not stalkers. 1 `xtime.get_game_sec()` + per object a cooldown hash read and `IsStalker`; per stalker `alive()` + `xcreature.is_unscriptable` (weak-keyed cache, 0 luabind on hit) + one `alife_object(id)` existence check for admitted NPCs only. |
| `_select_eligible` sort | O(K log K) where K = eligible count. `table.sort` over an array of tables. |
| Per NPC visit | O(items) inventory walk. 12 `item_in_slot` (one per main slot) + ~2 `parse_list` (ammo_class for slots 2 and 3) for state, plus per-item policy (hashes + clsid + IsItem/IsWeapon/IsOutfit/IsHeadgear/IsArtefact bridges). |
| Per trader visit | O(items), single walk. Per item: `xinventory.get_category` (cached kind/class) + 1 `condition()` field read for wear-category items only. |
| Per release | 1 `alife_object` + 1 `alife_release`. |
| Per cycle dt | Single-digit ms for typical batches (20 NPCs * 1 per frame = 20 frames). |
| Idle cost | 1 `xslice.is_active` hash lookup per actor_on_update + 1 `os.clock()` compare. |

---

## Files

| File | Lines | Purpose |
|---|---|---|
| ag_online_guard.script | 354 | Online Guard: collection, squad grouping, protection, frame-spread release, PDA notify, orchestration |
| ag_offline_guard.script | 306 | Offline Guard: offline density scan per switch_distance cell, per-cell offline cull, public `release_hoarder` for the offline pass |
| ag_queue.script | 133 | Release-queue strategy: 4 priority tiers, round-robin/linear fairness fill (pure Lua) |
| ag_smart_sanitizer.script | 122 | Smart Sanitizer: repairs corrupted already_spawned respawn counters to the live count |
| ag_inventory_guard.script | 423 | Inventory Guard: online inventory scanner, public `apply_policy`, xslice scheduler with per-NPC cooldown, full-bag walk with a per-visit release budget, ID budget response, Offline cleaner decorator over vanilla `clean_npc_inv` with the frame-spread AlifeGuard choice |
| ag_mcm.script | 191 | MCM defaults, UI definition, button handlers (reset through xmcm) |
| _ag_manifest.script | 8 | Identity data: name, version, required xlibs, moddb page |
| _ag_init.script | 193 | xlibs + modded-exes/AOEngine dependency gate, platform status footer, update check |
| ag_test.script | 780 | Dormant console tooling: offline-guard load/conformity driver, Inventory Guard flow + release-budget tests, and run_torture (toggle loop spawning squads online+offline and flooding/trimming every 5 seconds until the object count reaches the pressure tier (`xobject.get_id_tier`), exercising every guard under sustained load. Toggle off to tear down) |

Config: `gamedata/configs/alifeguard/ag_inventory_policy.ltx` holds the Inventory Guard per-category ceilings, `[ag_inventory_policy]` online and `[ag_inventory_policy_offline]` for the Offline cleaner's AlifeGuard choice (DLTX-overridable).

---

## MCM Settings

| Setting | Default | Effect |
|---|---|---|
| enabled | true | Master toggle |
| max | 120 | Trigger threshold (cull when total exceeds this) |
| buffer | 10 | Hysteresis gap (cull target = max - buffer) |
| check_interval | 30 | Seconds between checks |
| check_tasks | true | Protect task givers, companions, bounty/hostage targets |
| prioritize_distant | true | Farthest first (false = random) |
| squad_culling | true | Thin squad members before commanders (false = flat by distance) |
| round_robin | true | Spread removals evenly across factions and mutant types (false = linear) |
| pda | true | PDA notifications on cleanup |
| pda_sound | true | Play a sound with the cleanup notification |
| density_enabled | true | Offline Guard master toggle |
| density_trigger | 120 | Offline body count that flags a region as overcrowded (absolute, own setting) |
| density_target | 80 | Body count a flagged region is thinned to (0-300, clamped to trigger, 0 = lone commanders) |
| density_check_tasks | true | Protect task givers, bounty/hostage targets in the offline pass (own toggle) |
| density_interval | 1 | Seconds between offline scan steps (1-10) |
| sanitize_smarts | true | Periodic walk that clamps corrupted already_spawned counters |
| sanitize_interval | 300 | Seconds between periodic sanitizer passes (60-1800) |
| enabled_inventory | true | Inventory Guard scanner toggle. When off, no scheduler and no trims. |
| scan_cooldown_h | 12 | Per-NPC rescan cooldown in game-hours (1-72) |
| offline_cleaner | vanilla | Stalkers on other maps get vanilla's clean (vanilla), a frame-spread trim to `[ag_inventory_policy_offline]` (alifeguard), or none (off); vanilla's runs under every choice when the ID count is critical |
| log_level | WARN | Logger verbosity (ERROR/WARN/INFO/DEBUG) |

`alifeguard.log` holds every logger of the mod and the gate's `AlifeGuard`:
- `AG.ONLINE` (`ag_online_guard`), `AG.OFFLINE` (`ag_offline_guard`), `AG.SANITIZE` (`ag_smart_sanitizer`), `AG.INV` (`ag_inventory_guard`), `AG.TEST` (`ag_test`).
- Each guard sets its logger to `log_level`, and `ag_inventory_guard` sets the gate's. `AG.TEST` keeps xlog's DEBUG default.
- A test run of `ag_test` writes its flow to a separate `test_<mod>_<stamp>.log`.

Reset to defaults is xmcm's `reset` (`xmcm.create_config`): it writes every default, reloads `ag_mcm.cfg` and sends `mcm_option_restore_default`, which every guard handles like `on_option_change`, so each guard's own settings copy follows at once.
