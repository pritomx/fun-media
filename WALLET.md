# One wallet for Mama Ludu and Mama 29 (owner, 9 Dec 2026)

Same coins and the same owned sounds / movies in both games for a player signed in with Google.

- Module: `akash_wallet.py` (source: Chokka `ServerBackup/code/akash_wallet.py`). Copy it next to your server unchanged.
  Self-test: `python3 akash_wallet.py`.
- File: `~/web-server/wallet/wallet.db` on the game server (both servers run as `du`; env `AKASH_WALLET` overrides, use a temp file in tests).
- Who joins: ONLY a Google sign-in whose e-mail Google verified (`emailVerified` from accounts:lookup and provider google.com).
  Never password or guest accounts: they could claim someone else's e-mail and take that wallet.
- Your game name in calls: `"29"` (Mama Ludu uses `"ludu"`).

Hooks in a game server:
1. Google sign-in OK: `W.join("29", uid, verified_email, local_coins)` (adds the local coins once), then sync.
2. Balance: if `W.gid("29", uid)`: read `W.coins(g)`, change with `W.change(g, delta, "29", uid, why)` (None = not enough).
   Keep your own coins column as a mirror of the wallet.
3. Items: sync both ways at login / shop open / after a buy: `W.own(g, kind, your_owned_ids, "29")`, add `W.owned(g, kind)` items
   that are on to your list. kind = "sound" | "movie", ids = fun.json ids.
4. Item switched off: refund only if `W.refund_once(g, kind, id)` is True (the other game may have paid it).
5. Account delete / reset: `W.leave("29", uid)`.
