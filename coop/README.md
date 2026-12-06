# Sonic 3 A.I.R. — Online Co-op Edition

Online co-op for 2–8 players over a direct connection. Everyone plays in the host's stage, each with their own character, and everyone can see each other.

This is **phase 1** (the foundation). See "Roadmap" for what comes next.

---

## Playing

### 1. Set up `coop.json` (next to `Sonic3AIR.exe`)

**Host:**
```json
{ "Mode": "host", "Port": 28850, "PlayerName": "Sonic" }
```

**Everyone else:**
```json
{ "Mode": "join", "Address": "HOST'S IP ADDRESS", "Port": 28850, "PlayerName": "Knuckles" }
```

- Use the host's **public IP** (the host can look it up at whatismyip.com), or their LAN IP if you're in the same house.
- Use plain IP addresses; website-style names like `myhost.example.com` don't work yet.
- **The host must forward UDP port 28850** on their router to their PC. Joining players don't need to forward anything.
- If you'd rather not forward ports, tools like ZeroTier, Tailscale or Radmin VPN make a virtual LAN. Then use the host's address from that tool.

### 2. Start the game
- The co-op mod is already installed and turned on in this copy. It uses its own `savedata` folder, so your normal Sonic 3 A.I.R. saves are untouched.
- The first time you start it, it asks for the Sonic 3 & Knuckles ROM, like the normal game does. If you have it on Steam, it finds the ROM automatically.
- The connection starts as soon as the game starts. Status and player names show in the top-left corner while you're in a level.

### 3. Play
- Everyone starts a game (any save slot or no save, any character).
- Joining players get moved to the host's stage automatically.
- After that, progress only moves forward: **whoever finishes an act first moves everyone on** to the next one. The host follows them, everyone else follows the host. Nobody gets pulled back to an earlier act.
- **Badniks:** when anyone destroys a badnik, it's gone for everyone, wherever they are. If it's on your screen, it explodes. It also stays gone after you die or restart. Players who join mid-act get the list from the host. Kills are matched by the badnik's entry in the level layout, so they carry over between Sonic's and Knuckles' versions of a stage where those share the badnik.
- **Teleport:** pause, then press **left/right** to pick a player in your stage ("TELEPORT TO: name"), and choose **Continue**. It works like a restart at a checkpoint, so the level loads properly around you, and you keep your rings, time and shield.
  - Normally you land right where they are.
  - If they're in a boss fight, an auto-scrolling part, or anywhere the camera is locked, you land at **their last starpost** instead, exactly as if you'd touched it, and run the rest of the way. Landing in the middle of scripted events can break them, while starposts are what the game is built to restore from.
  - Mod setting *Teleport To: Their Starpost* always uses their last starpost, the safest choice.
- **Bonus and special stages:** you come back from a bonus or special stage with your shield, whether you had it before or got it in there.
- Players in a special or bonus stage count as "away": they're not shown, can't be teleported to, and the boss waits for them.
- **Bosses:** boss health is shared. Every hit anyone lands counts on everyone's boss, which flashes and reacts as if you'd hit it, and it's defeated for everyone together. If you get there late, your boss already has the damage others did. This includes bosses with unusual weak points, like Carnival Night 1 (hit by knocking its spinning top into it).
- **Dying at a boss:** if a teammate in your stage is still alive, you **spectate** instead of restarting, and the fight keeps going on your screen. If the boss ends the act (signpost, capsule), you stay down once it's beaten and go on to the next act together with everyone, starting fresh there. After a boss in the middle of an act, you're brought back next to a teammate. If everyone dies (or restarts from the pause menu), everyone restarts as usual and the boss starts over at full health; a teammate who is only just back from that doesn't count as still fighting.
- **Out of lives:** online there's no Game Over while others are still playing. You stay down, and anyone alive can give you one of their lives with the **Back** button (they need at least 2; free with the "infinite lives" option). You come back next to a teammate, or at your last starpost if nobody's in your stage. Only when nobody else is left alive is it the real Game Over.
- **Getting to the boss (the host's settings count for everyone):**
  - *Boss: Move Everyone There* (default on): when someone reaches a boss, everyone else in the stage is teleported there.
  - *Boss: Wait for Everyone* (default off): the game holds at the boss with "WAITING FOR EVERYONE..." until all players are there. Press Start to go ahead anyway; it also gives up after a minute.
  - *Boss: Extra HP per Player* (default off, host decides): each boss takes this many extra hits (0–8) for every player beyond the first, e.g. +2 with 4 players = 6 extra hits.
  - *Next Act: Others Follow After* (default 20 seconds, host decides): when someone reaches the next act first, everyone else gets this long to get there by themselves (a countdown shows at the top) before they are moved.
- **Special stages:** when someone jumps into a giant ring, everyone else in the stage comes along, unless they're in a boss fight. Each player plays their own Blue Spheres stage, and comes back to where they were standing. When you're done, the results screen shows "WAITING FOR OTHERS..." until everyone has finished (2 minutes at most). **If anyone wins, everyone gets the emerald**, including players who stayed behind. A giant ring someone used is gone for everyone in that act, including the 50-ring bonus rings once you have all the emeralds. Every new zone starts with all its giant rings back, however you got there.
- **Late joiners and emeralds:** anyone who joins mid-run gets the host's Chaos and Super Emeralds (you never lose any of your own).
- **Ice Cap ice blocks:** when a Freezer badnik freezes someone, everyone sees the ice block around them, and anyone can break them out the way a CPU Tails does: roll or spindash into it, or come down on it while rolling. You bounce off it, as in the game.
- **Axel Gear (Sparkster 2)** may crash some boss fights: Angel Island 2, Hydrocity 2, Marble Garden 2, Carnival Night 2, Flying Battery 2 (Hang Mobile), Ice Cap 2, Launch Base 2 (Beam Rocket), Sandopolis 2, Lava Reef 2 and Sky Sanctuary (Mecha Sonic: on foot, or the first part for Knuckles). Mod setting *Boss: Axel Gear Shows Up*: Never, 50% (default), 75% or Always; the host's choice counts, and everyone gets the same result (on every try of that fight). This works in single player too.
  - He dashes in along the top of the screen, flies around in diagonals, and attacks: a diagonal dash at you that bounces off the screen edges, a dash straight down, and his spin, bouncing around. He can only be hit between attacks, not while dashing or spinning.
  - He takes 8 hits (plus *Extra HP per Player*), and his health is shared like any boss. He flees once 3/4 of it is gone, or at half if Robotnik is beaten first. In Sky Sanctuary he fights to the end.
  - The act doesn't end while he's still there: the capsule's results, Launch Base's Big Arms and Mecha Sonic's next part wait until he's gone.
- **Other players' projectiles and helpers** show up on your screen exactly as their game drew them: Sakuya's knives, Flandre's fireballs and her Hyper form's little Flandres, Nack's cork, Reimu's gohei, Cream's Cheese when it flies off (and her Super form's Chao), and Super / Hyper Tails' flickies. They're only pictures here: they don't hit anything on your screen (badniks they destroy are gone for everyone anyway). Mod setting *Other Players' Projectiles*: Show, See-Through or Hide, just for you.
- **Bosses that push back:** Robotnik's escape at the end of Death Egg, the Death Egg robot and Mushroom Hill 2 stop or knock back whoever hit them. Only the player who actually landed the hit gets that, not everyone.
- **Tails carrying:** when another player is flying as Tails, they pick you up when you're just below them, whether you jump up to them or are standing on the ground, just like a player-controlled sidekick Tails. Hold down to avoid being picked up. Press jump to let go (hold a direction to jump off sideways). Getting hurt, or Tails landing or stopping flying, drops you. You still collect rings and hit badniks while hanging on. Your own game does the carrying, using Tails' position and speed, so it isn't affected by lag on your side. Tails may look a little ahead of where they are on their own screen when the connection is slow.
- Mod settings (Options → Mods → Online Co-op): player names, off-screen markers, solid or see-through players, and the boss options.
- **Riding on Sonic:** as Sonic (or a character based on him), duck and press **C** (X on most controllers), the same as Amy XL's ball mode. A and B still spindash. He goes into the looping part of his victory pose and waits. Pressing any direction cancels it. Another player leaps onto his back, the same way as onto a gliding Knuckles, and then Sonic runs and jumps as usual with them holding on. His speed and jumps don't change. Riders get the same things as on Amy XL's ball: they can't be knocked off by hits, they plough through badniks, they get the rings and monitors Sonic runs through, and B does their character's ride ability (Sonic types boost him, Knuckles types start the invincible power charge, which also lets their mount break the walls and rocks only Knuckles can break, Tails types swap to carrying him, Blaze holds B for the flame boost, Fang, Cream, Reimu, Sakuya and Flandre attack). Jump to get off. When the last rider gets off, Sonic is back to normal.
- **Keep Online Co-op at the top of your active mods list**, so it runs around other mods' changes. Some character mods (like Amy Galore) replace game functions the co-op mod hooks into.

### Modded characters
Each game records the exact sprites it draws for its own character, plus that character's colours, and sends them to everyone. Other games redraw exactly those sprites. This works with any character mod, however it's built internally.
- If **you have the same character mod installed** (it doesn't need to be the character you're playing), you see that player's modded character with their colours.
- If you **don't** have it, you see the original character in its original colours.
- Every other player (up to 7) gets their own colours, in palette lines 16–29, which the game only uses in Blue Spheres, so lines 10–15 stay free for character mods.

### Version check
Everyone needs the same co-op mod version. If versions differ, the host turns the joining player away and their screen says why.

### Matching the host's mods
The game connects as soon as it reaches the main menu. A joining player whose active mods differ from the host's gets the host's list switched on automatically, in the host's order, while still in the main menu, before pressing **Normal Game**. Mods the host doesn't use are switched off. It's saved, so it stays that way after a restart.
- Only mods you have installed can be switched on. Any of the host's mods you're missing are named at the top of the screen ("you don't have: ..."): get those from the host.
- If you're already playing when you connect, the top of the screen says so; go back to the main menu and it switches there.
- **Mods that stay out of the sync:** a mod can put `"OnlineCoopSync": "Ignore"` in its `mod.json` (in `"Metadata"`), for example a music mod. Then the host doesn't send it, and every player keeps their own: whether it's on, and which one. Yours stay on, at the bottom of your list.
- After updating to a new version of this co-op build, the first start may say "Failed to load 'scripts.bin'". Press OK (or delete `saves/scripts.bin`); the game rebuilds it.

---

## Building (no compiler needed on your PC)

GitHub builds the game for you. Each build downloads the **newest stable** Sonic 3 A.I.R. release from Eukaryot's repository and applies the co-op changes on top. Stable is what character mods are made for.

1. Your GitHub repository needs just two things: the `coop` folder, and the workflow file at `.github/workflows/` (any name ending in `.yml`).
2. Open the **Actions** tab. If GitHub asks, click "I understand my workflows, go ahead and enable them".
3. Pick **Build Co-op (Windows)** → **Run workflow**. It also runs automatically whenever you change files in the repository.
4. When it finishes (about 30 min the first time, faster after that), download **Sonic3AIR-Coop-Windows** from the bottom of the run page. That zip is the game. `GAME VERSION.txt` inside says which release it's built on.

**Linux:** pick **Build Co-op (Linux)** instead (about 15-20 minutes) and download **Sonic3AIR-Coop-Linux**. Inside is `Sonic3AIR-Coop-Linux.tar.gz` (a .tar.gz, so the game file stays runnable). On the Linux PC: `tar xzf Sonic3AIR-Coop-Linux.tar.gz`, put the ROM in the `Sonic3AIR-Coop` folder, then run `./sonic3air_linux` from inside it. It's built for 64-bit PCs (x86_64) and needs `libcurl`, which almost every Linux desktop already has. Windows and Linux players can play together as long as both builds have the same co-op version.

### Updating to a new Sonic 3 A.I.R. version
Just run the workflow again; it picks up the newest stable release by itself. If a game update moved one of the few spots the co-op changes hook into, the "Apply co-op changes" step fails and says exactly which file and spot. In **Run workflow** you can also type a specific version, like `v26.03.28.0-stable`, or `master` for the newest test version.

---

## Files

| Path | What it is |
|---|---|
| `coop/engine/CoopNet.h/.cpp` | The engine addition. It has no Sonic-specific code: it passes messages between players and can record which sprites were drawn for a given object. |
| `coop/apply_coop.py` | Copies those files into the game source and adds a few marked lines (`// CoopNet addition`) to 4 existing engine files and the Visual Studio project. Each edit looks for a short piece of the original text, so it keeps working across game versions. |
| `coop/mod/S3AIR Online Coop/` | The co-op script mod (all gameplay sync lives here). |
| `coop/coop.json`, `coop/README.md` | Example config and this guide. |
| `.github/workflows/build-coop-windows.yml` | The GitHub build (Windows). |
| `.github/workflows/build-coop-linux.yml` | The GitHub build (Linux). |

### `Net.*` functions available to scripts
```
Net.host(u16 port) -> bool             Net.join(string address, u16 port) -> bool
Net.startFromConfig() -> bool          Net.leave()
Net.setSignature(string)               Net.setPlayerName(string)
Net.getState() -> u8                   Net.isHost() / Net.isOnline() -> bool
Net.getLocalPlayerId() -> u8           Net.getNumPlayers() / Net.getMaxPlayers() -> u8
Net.isPlayerConnected(u8) -> bool      Net.getPlayerName(u8) -> string
Net.getStatusText() -> string
Net.send(u8 target, u32 address, u16 bytes, bool reliable) -> bool      (target 0xff = everyone)
Net.receive(u32 address, u16 maxBytes) -> u16 size (0 = nothing)      Net.getLastSender() -> u8
Net.setCaptureTag(u8 index, u64 spriteTag)                              (index 0..15, tag 0 = off)
Net.getCapturedSprites(u32 address, u8 maxCount) -> u8 count            (sprites drawn last frame with those tags, 0x20 bytes each)
Net.getCapturedSpritesForTags(u32 address, u8 maxCount, u8 firstIndex, u8 lastIndex) -> u8 count   (only those tags; +0x0f = tag index)
```
Player 0 is always the host. The host passes messages between joining players automatically.

---

## Roadmap

| Phase | Feature | Status |
|---|---|---|
| 1 | Host/join, everyone in the host's stage, seeing each other (including modded characters and their colours) | **Done** |
| 2 | Enemy kills synced: an enemy one player kills is gone for everyone (by its level slot, not its position) | **Done (needs in-game testing)** |
| 2 | Teleport to another player from the pause menu | **Done (needs in-game testing)** |
| – | Off-screen markers only show on some animations | Known issue, on hold |
| 3 | Boss health shared; the host keeps the real hit count | **Done (needs in-game testing)** |
| 3 | Dying during a boss fight: watch the others until the boss is beaten | **Done (needs in-game testing)** |
| 3 | Options: pull everyone to the boss when one player arrives, or wait for everyone before it starts | **Done (needs in-game testing)** |
| 4 | Special stages: everyone enters together; a waiting screen until all finish; the emerald counts if **anyone** wins | **Done (needs in-game testing)** |
| 5 | Tails can carry other players | **Done (needs in-game testing)** |

## Testing status
- **Networking:** tested over real UDP with 3 players: joining, player list, messages to everyone or to one player, the host passing messages along, version mismatch rejection, and players leaving. All passed.
- **Builds:** the co-op changes apply to both stable 26.03.28.0 and the newest test version, and stable plus co-op builds and links.
- **Mods together:** the co-op mod compiles and starts its connection alongside Reimu Rei-mu'd and Amy Galore Plus, in any load order. Two game copies connect.
- **Played in a real level (version 0.1):** both players in the same stage, in the right positions, with the right animations.
- **Not yet seen in a real level:** replaying modded character sprites and sending each player's colours (new in 0.3).
