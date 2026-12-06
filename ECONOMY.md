# Shared economy (reference: Mama Ludu's ludo_server.py, Dec 6 2026)

| What | Value | Mama Ludu | Mama 29 | Mama Carrom |
|---|---|---|---|---|
| Starting coins | 5,000 | yes | yes || 5,000 (local, not deployed) |
| Daily streak, day 1-7 | 500, 750, 1,000, 1,500, 2,000, 3,000, 5,000 | yes | yes (Dec 6) || 500..5,000 (local, not deployed) |
| Rewarded video coins | 500, 10 a day, 20 s apart | yes | yes || 500, 10 a day, 20 s apart (local, not deployed) |
| Wheel: free spin every | 6 h; 3 extra spins by video a day | yes | yes (was 5 videos) || yes (6 h + 3 video spins) (local, not deployed) |
| Wheel prizes | 12 weighted sectors, average ~445 | yes | NO: 8 sectors, own odds || yes (12 slices) (local, not deployed) |
| Coin packs ($0.99 / 1.99 / 4.99 / 9.99 / 19.99) | 10,000 / 22,000 / 60,000 / 130,000 / 300,000 | yes (+ 800,000 at $49.99) | yes (Dec 6; no 6th pack) || 10k/22k/60k/130k/300k (local, not deployed) |
| Starter pack (one time) | 30,000 coins + a rare avatar + no ads | yes | 30,000 + no ads || 30,000 + no ads (local, not deployed) |
| Remove ads | one time | yes | yes || yes (local, not deployed) |
| VIP monthly | 4,000 coins a day for 30 days + no ads | yes | yes (Dec 6; was 2,000) || 4,000 a day (local, not deployed) |
| Daily missions | 3 a day, about 150-500 coins each; chest 1,000 when all are claimed | yes | yes (Dec 6) || yes (200-700 + chest 1,000) (local, not deployed) |
| Season top 3 | 50,000 / 25,000 / 10,000 | yes (weekly/15 days) | yes (15 days) || yes (online wins only) (local, not deployed) |
| Fun shop | sound 2,500, movie 6,000 (fun.json) | yes | yes (Dec 6) || yes (fun_sync) (local, not deployed) |
| Offers | server offers.json: store / coins / items types, flash deals that repeat (every/phase/hours), badges | yes | NO: 3 fixed real-money bundles (offer_1..3) || none yet (local, not deployed) |

Game-specific items (tokens/boards vs card backs/tables vs strikers/boards) keep each game's own list, priced by tier at similar levels.
Still to do: Mama 29's wheel and offers.json system; Mama Carrom: done locally (Dec 7), waits for the owner's deploy and package id; no offers yet.
Mama Carrom only: computer wins pay 100 (30 a day), match bets 100/500/1,000/5,000 with 10% rake, XP +50 win / +15 loss, level = 1 + xp/200; shop strikers/boards/coin sets, 3 tiers x 6.
