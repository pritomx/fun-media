# fun-media

One source for the Fun shop (Sounds | Movies) of all three games: **Mama 29** (Twenty Nine), **Mama Ludu** (Chokka) and **Mama Carrom**.
Owner's decision (Dec 6 2026): public repo, the same items and the same prices in every game, and the same starting coins, economy and offer types.

- `sounds/snd_N.ogg`, `movies/clip_N.mp4` + `thumb_N.png`: the media. N is permanent; never reuse or renumber it.
- `sounds/catalog.txt`, `movies/catalog.txt`: the apps' existing format (`N|English|Bangla|mood`), kept in step with fun.json.
- `fun.json`: the list every app and server reads: `{"all_off", "sounds": [{"id", "en", "bn", "mood", "price", "free", "new", "off"}], "movies": [...]}`.
  Prices: sound 2500, movie 6000; free: sounds 0, 1, 2 and movie 0.
- Remove an item: `"off": true` (servers hide it and refund buyers). Add one: the next free N, with its files and a fun.json entry.
- Raw base for downloads: `https://raw.githubusercontent.com/pritomx/fun-media/main/`

Each game: copy fun.json + media into its Resources at build time (offline play), read prices/off from fun.json on its server, and may stream items it does not bundle from the raw URL.
Economy alignment (starting coins, daily, wheel, ads, fees, shop tiers, IAP packs, offers): see `ECONOMY.md` once agreed.

## For each game's agent (Mama Ludu, Mama Carrom, Mama 29)
The owner asked for all three games' shops and economy to be combined (Dec 6 2026):
1. Fun tab = Sounds | Movies from this repo: same items, same ids, same prices (fun.json). Copy the media and fun.json in at build time; your server reads fun.json for price/free/off.
   Mama 29's copy step is `Tools/fun_sync.py` in the TwentyNine project; reuse it.
2. The same starting coins, daily streak, wheel, rewarded-ad rewards and caps, table fees and prizes, tiered shop prices, IAP packs (coins, starter, no ads, VIP, first purchase double) and offer types.
   The agreed numbers go in `ECONOMY.md` here (Mama Ludu's values are the reference).
3. Never push media that is not already in all games without the owner's word.
