# RealmRelay

Gno realms are immutable. A bug fix or new feature means deploying a new path
(`.../v1`, `.../v2`, `.../v5`), and users who keep the old link find their funds
stuck in the old version. RealmRelay gives every realm a safe way to hand its
users over to the next version.

## Live on Onyx testnet (onyx-1)

| | Link |
|---|---|
| `p/relay` package | [gno.land/p/g1r0wh…x4mz/relay](https://onyx.testnets.gno.land/p/g1r0wh7t0pzgge2j5g0j6plenq9y7xwdr240x4mz/relay) |
| Tip Jar v1 (deprecated, shows the banner) | [tipjar/v1](https://onyx.testnets.gno.land/r/g1r0wh7t0pzgge2j5g0j6plenq9y7xwdr240x4mz/tipjar/v1) |
| Tip Jar v2 (received the migration) | [tipjar/v2](https://onyx.testnets.gno.land/r/g1r0wh7t0pzgge2j5g0j6plenq9y7xwdr240x4mz/tipjar/v2) |

The full flow has run on-chain: deposit into v1, deploy v2, deprecate v1, then one `MigrateFrom` call moved the balance into v2. v1 now shows 1 user / 1 GNOT migrated, and v2 shows the same 1 GNOT with a "moved from v1" badge.

## Pieces

| Path | What it is |
|---|---|
| `p/relay` | Reusable package. Embed a `*relay.Lifecycle` in any realm to get: admin-only `Deprecate(successor)`, `AssertActive()` to close deposits, a "moved to vN" `Banner()` for Render, and `AssertSuccessor()` so funds are released only to the designated new version. |
| `r/tipjar/v1` | Demo realm v1. Tips, withdrawals, and `ReleaseForMigration`, which only the successor can call. |
| `r/tipjar/v2` | Demo realm v2 with a leaderboard. Users call `MigrateFrom` to pull their v1 balance across in one step. |

## How migration works

1. The admin calls `v1.Deprecate("…/tipjar/v2", note)`. After that, v1 shows a banner and refuses new deposits. Withdrawals stay open.
2. A user calls `v2.MigrateFrom()`. v2 calls into v1, and v1 checks that the caller is its designated successor before sending that user's balance to v2's address. v2 checks that the coins arrived and then credits the user.
3. The old version never imports the new one, so this works for a version that was deployed long before its successor existed.

Migration is opt-in. Nothing moves unless the user asks.

## Run the tests

```bash
gno test ./... -v
```
