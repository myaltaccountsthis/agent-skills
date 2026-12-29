---
name: roblox-script-architecture
description: Design, implement, or review Roblox Luau features that span server gameplay, shared modules, client state and UI, or tag-driven world behavior. Use for script responsibilities, player data flow, and module boundaries.
---

# Roblox script architecture

Trace the requested behavior from its initiator to the authoritative change and the resulting display. Find the existing scripts, remotes, state owners and listeners along that path. Reuse their conventions. The names below illustrate responsibilities. Introduce only the boundaries the feature needs.

For example, a shop screen sends an item ID. The server resolves the item and price, commits the purchase, and sends the buyer the changed balance and inventory entries. The screen renders confirmed state.

## Server scripts

- **Startup Script** in `ServerScriptService` wires dependencies and lifecycle events. Handle existing players and later arrivals with the same idempotent setup. Clean up on departure.
- **Gameplay handlers** accept intent. Check request frequency, shape, finite numbers, allowed IDs, permissions and current state as applicable. After any yielding work, recheck eligibility. Keep the final balance check, debit and grant together without yielding.
- **DataManager** owns profile mutations. Prefer named operations such as `AwardCoins` and `TryPurchase` over direct table edits. Separate spendable balances from lifetime earnings. Publish only approved fields to the owning client. Use a snapshot for initialization and recovery, then batch changed fields and inventory entries by stable ID.
- **StartingData** is a server-only ModuleScript beside DataManager. Keep editable profile defaults together in `StartingData.new()`. Construct fresh tables, including nested values, on every call. Derive the server profile type from the factory. Use it for new records only. Migrate existing profiles explicitly, preserving saved values including zero and false.
- **Persistence** migrates existing records and keys profiles by user ID. Never write defaults after a failed read. Resolve waiters on load failure or departure. Reuse existing session management. For direct data store access, protect requests with `pcall`, bound retries, serialize saves per player and check session ownership inside `UpdateAsync`. Keep its callback free of side effects. Coordinate autosave, departure and shutdown through one save path.

## Shared ModuleScripts

Keep public definitions, Luau types, validators and preview formulas in `ReplicatedStorage`. Treat definitions as read-only and create fresh mutable tables for each session or trade offer. Run authoritative checks on the server even when the UI shares the formula. Keep private assets and server-only decisions out of replicated modules. Format numbers at the display boundary.

## Client scripts

- **ClientData** owns remote listeners. Expose getters and signals while keeping writable events private. Mark ready only after a complete snapshot. If patches arrive early, use revisions to apply only newer changes or request a fresh snapshot.
- **Apply a patch in two passes.** First capture previous values and write every incoming field. Then iterate incoming keys and notify subscribers with new and previous values. This lets callbacks read related fields consistently and preserves changes to `false`. Define explicit removal semantics for inventory entries. Keep fields that must agree in the same message.
- **UI controllers** subscribe and render current state once ready. Sort a separate display list, update rows by ID and retain a full redraw for recovery. Disconnect listeners when the view is destroyed. Keep persistent client behavior in `StarterPlayerScripts` and screen-specific wiring with its UI in `StarterGui`.

## Tagged world behavior

Use CollectionService tags for shared behavior, attributes for per-instance settings and folders for ownership. Connect added and removed signals before processing `GetTagged`. Validate class and location, attach once per instance, then disconnect and clear bookkeeping on removal. A tag identifies candidates. The server decides whether an interaction earns a reward.

## Verification

Choose checks that exercise the changed boundary. Delay a snapshot, fail a load, toggle a boolean off, reopen a view or retag an instance. For private replication, verify with two clients that only the intended player receives updates. Use isolated test data for persistence checks. Report what ran and distinguish static findings from observed behavior.
