<p align="center">
  <img src="assets/banner.svg" alt="RealmRelay: safe upgrades for immutable Gno realms" width="100%">
</p>

<p align="center">
  <a href="https://onyx.testnets.gno.land/r/g1r0wh7t0pzgge2j5g0j6plenq9y7xwdr240x4mz/tipjar/v2"><img alt="Live on Onyx testnet" src="https://img.shields.io/badge/live-onyx--1%20testnet-22c55e?style=for-the-badge"></a>
  <img alt="Gno v1.8.1" src="https://img.shields.io/badge/gno-v1.8.1-6366f1?style=for-the-badge">
  <img alt="Tests: 5 passing" src="https://img.shields.io/badge/tests-5%20passing-16a34a?style=for-the-badge">
  <a href="https://dorahacks.io/hackathon/gnome-tavern/detail"><img alt="Gnome Tavern Hackathon" src="https://img.shields.io/badge/Gnome%20Tavern-hackathon-f59e0b?style=for-the-badge"></a>
</p>

<p align="center">
  <b>Gno realms can't be upgraded in place. RealmRelay lets v1 hand its users to v2, safely and only when each user opts in.</b>
</p>

---

## 🧩 The problem

Every realm on Gno.land is immutable. A bug fix or a new feature means deploying a **new package path**, and projects in this very hackathon already live at `/v1`, `/v2` and `/v5`.

Each time that happens:

- 🔗 users keep the **old link** and never learn there is a new version,
- 💸 their **balances stay behind** in the old realm,
- 🤷 nobody can tell **which version is the real one**.

## ✨ What RealmRelay does

| | |
|---|---|
| 🏷️ **Deprecate** | The admin marks v1 as replaced by v2. This can happen once and cannot be reversed, so users know the successor will never be swapped. |
| 🚧 **Close deposits** | `AssertActive()` stops new money from flowing into the old version. Withdrawals stay open, so no one is ever locked in. |
| 📢 **Banner** | v1's gnoweb page shows a "moved to v2" banner with a link to the new version. |
| 🔁 **Opt-in migration** | The user calls `v2.MigrateFrom()`. v1 releases that user's balance **only to its designated successor**, and v2 checks that the coins really arrived. |

> 💡 **Key design choice:** the old version never imports the new one. That is impossible anyway, because v2 did not exist when v1 was deployed. Instead, **v2 imports v1** and pulls each balance across on request, while v1 trusts nothing except the successor its admin recorded.

## 🔄 How a migration flows

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    actor User
    participant V1 as tipjar/v1
    participant V2 as tipjar/v2

    Admin->>V1: Deprecate("…/tipjar/v2")
    Note over V1: banner on · deposits closed
    User->>V2: MigrateFrom()
    V2->>V1: ReleaseForMigration(user)
    V1->>V1: caller == successor? ✅
    V1-->>V2: send user's GNOT
    V2->>V2: coins arrived? ✅ credit user
    V2-->>User: balance now in v2 🎉
```

## 🌐 Live on Onyx testnet (`onyx-1`)

| Piece | Link | What you'll see |
|---|---|---|
| 📦 `p/relay` | [gno.land/p/…/relay](https://onyx.testnets.gno.land/p/g1r0wh7t0pzgge2j5g0j6plenq9y7xwdr240x4mz/relay) | The reusable package source |
| 🟠 Tip Jar v1 | [tipjar/v1](https://onyx.testnets.gno.land/r/g1r0wh7t0pzgge2j5g0j6plenq9y7xwdr240x4mz/tipjar/v1) | Deprecation banner · 1 user / 1 GNOT migrated |
| 🟢 Tip Jar v2 | [tipjar/v2](https://onyx.testnets.gno.land/r/g1r0wh7t0pzgge2j5g0j6plenq9y7xwdr240x4mz/tipjar/v2) | Leaderboard with a "moved from v1" badge |

The full flow has already run on-chain: deposit into v1 → deploy v2 → deprecate v1 → one `MigrateFrom` call.

## 🛠️ Use it in your own realm

```go
import "gno.land/p/g1r0wh7t0pzgge2j5g0j6plenq9y7xwdr240x4mz/relay"

var lc = relay.New(admin) // admin = who may deprecate this version

func Deposit(cur realm) {
	lc.AssertActive() // closed once deprecated
	// ...
}

func Deprecate(cur realm, successor, note string) {
	lc.Deprecate(cur.Previous().Address(), successor, note)
}

// Only the successor can pull a user's balance.
func ReleaseForMigration(cur realm, user address) int64 {
	lc.AssertSuccessor(cur.Previous().PkgPath())
	// zero the balance, send coins to cur.Previous().Address(), return amount
}

func Render(path string) string {
	return lc.Banner() + "# My realm\n..." // banner only appears once deprecated
}
```

## 📁 Project layout

```text
realmrelay/
├── p/relay/          reusable package: Lifecycle, Banner, AssertActive, AssertSuccessor
├── r/tipjar/v1/      demo realm v1 (tips, withdraw, deprecate, release)
├── r/tipjar/v2/      demo realm v2 (leaderboard + MigrateFrom)
└── gnowork.toml      links the packages for local tests
```

## 🧪 Run the tests

```bash
gno test ./... -v
```

```text
ok   ./p/relay      TestLifecycle, TestHelpers
ok   ./r/tipjar/v1  TestTipJarV1Lifecycle, TestGnotFormat
ok   ./r/tipjar/v2  TestMigrateFromV1
```

The tests cover these cases: a non-admin can't deprecate, deposits close after deprecation, a random realm can't pull funds, only the successor can release them and only once, and a user with nothing in v1 can't migrate.

## 🗺️ Roadmap

- [ ] Migrate more than balances (any state, through a simple `Export` and `Import` pair)
- [ ] A small registry page listing the chain of versions (v1 → v2 → v3) for each app
- [ ] Give an "early migrator" badge to users who move across

---

<p align="center">Built for the <a href="https://dorahacks.io/hackathon/gnome-tavern/detail">Gnome Tavern Hackathon</a> on <a href="https://gno.land">Gno.land</a> · by <a href="https://github.com/Shruti-Gupta-8">Shruti Gupta</a></p>
