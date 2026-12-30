# Klaro verse roadmap

Written December 29, 2026. The party details are in `Klarealm_adventure_parties_plan.md`. The net code details are in the Architecture plan doc and in `Klaro_Town_shared_keeper_work_2026-12-28.zip`.

## Order of work (Jix, December 29, 05:00: one by one, each in the game before the next starts)

- [x] Card and board tables on the shared keeper
- [x] Klarealm on the shared keeper, first part
- [x] 1. Adventure parties, first playable version (update rpg87)
- [x] CHECKPOINT: a full copy named Klaro_verse_CHECKPOINT_after_parties in the test 18 folder, with the saved map edits
- [x] 2. New bosses and 126 new monster places (spots approved)
- [x] 2b. Parties meet, help each other, share camp fires, dance and play together (update rpg92)
- [x] 3. Giant moth boss: Moonwing moth, level 29, Grave woods (update rpg93)
- [x] 4. Automatic tests with fixed input and output, also for the Mac: 108 tests in about 2 minutes, `node tests/auto/run.mjs`, guide in tests/auto/MAC_GUIDE.md
- [ ] 5. (Klarealm fights done in rpg94, soccer and pickleball in rpg95; now kart and arcade, then office games) Rest of the net code: Klarealm attack messages, soccer, pickleball, kart, arcade, office games
- [ ] 6. Private test version
- [ ] 7. Later ideas (see below)

## How we work: fast rounds

1. One feature at a time, in small steps that Jix can play. Each step is its own update.
2. Checks before each update: code errors, runtime errors, one short run with two players. Nothing longer.
3. Jix plays, says what feels wrong, uses `/report` for sync problems. The fix comes in the next step.
4. Numbers that shape the feel sit in one table, so balancing takes minutes.
5. Long tests run apart from this: only for net code, and later by script on the Mac.
6. Backup with every update, so going back is always possible.

Adventure parties, step by step:
- Step 1: parties walk around, explore, find their way and jump
- Step 2: they fight as a team: roles, healing, mana, dodge and block, fear and fleeing, reviving
- Step 3: camp fires, talking, bard songs and dancing
- Step 4: balance after Jix has played

After that: new bosses and 20% more monsters (proposal map), then automatic tests, then the rest of the net code.

## Rules Jix decided

- The game stays an artifact, for the office only. The code is kept ready for a server.
- Net code is the top priority.
- New features get light testing: code errors, runtime errors, one short check with two players. The net code itself is tested fully.
- Personal for each player: chests, drops, ropes, ladders, bridges, bells, levers, pools and other puzzles.
- Shared for everyone: hurt travelers, monsters, fights, parties.
- Saved map edits are never moved or changed.
- Every visible feature gets a What's new line. Owner tools do not.
- Every update gets a backup zip in the test 18 folder.

## 1 and 2. Net code

Done and in the game: problem recorder (`/report`), network meter (`/net`), shared keeper, air hockey, billiards fix, movement sent on change.

Still to do:
- [x] Klarealm: who runs a map, kills once, hits confirmed
- [x] Card and board tables: the game survives when the host leaves
- [x] Klarealm: fewer messages in fights (most come from attacks)
- [x] Klarealm: traps older than 2.5 seconds are not seen by someone who arrives later
- [x] Klarealm: more than 36 effects at once are cut
- [x] Soccer and pickleball (rpg95)
- [ ] Kart and arcade machines (in progress)
- [ ] Office Spies: ends without a winner when the host leaves
- [ ] Slacker: sends its whole state each time
- [ ] An automatic warning when new code sends data without the shared system
- [ ] Private test version of the game
- [ ] `/report` saves a file (today it copies the text)

Known small issues:
- Air hockey on slow internet: the other mallet is about 0.27 m off
- A zigzagging friend can make tiny jumps on slow internet
- A duplicated browser tab in a match can give a wrong score
- All pages can see all card hands in the shared data

## Automatic tests

Goal: scripted, deterministic, one command, no person needed.
- [x] Fixed seed, fixed player actions, fake clock, fixed lost messages
- [x] Output must match exactly: health, kills, EXP, scores, positions
- [x] Game rules run without a browser and without real time
- [x] One command, a short result file that lists only failures
- [x] Every failure can be replayed exactly
- [x] Runs on a Mac, with a guide for Claude Code
- [~] Not tried on a real Mac yet: Claude Code writes the results into the test 18 folder
- Not covered by this: look, feel, FPS, the real Claude platform. One short round by people stays useful.

## More monsters

- Jix means twice as many places and routes, not more monsters in one circle
- Today (map: klarealm_monster_map.png): 704 places with 3,459 monsters, 487 stay and 217 roam on routes, 5 bosses
- Jix decided (04:06): more bosses in the middle and top part, more roaming bosses, about 20% more monsters in spots with few monsters, not too close to puzzles
- Proposal: klarealm_new_monsters_proposal.png and klarealm_new_monsters_proposal.json: 7 standing bosses, 5 roaming bosses, 126 places with 693 monsters, at least 18 m from any puzzle piece (bosses 26 m)
- [x] Jix said yes to the spots (04:35)
- Bosses fight each other when their groups are enemies (works today, for example dragon against demon)
- Done: Giant of the peak on Eagle cliffs; bosses can be placed in the map editor (choose an enemy, Kind, BOSS)
- [x] Giant flying moth boss (Jix, 04:19): no moth model exists in the asset folder, so it gets built in code in the same low poly style; idea: roams at night, drawn to camp fires and lanterns, dusty wing attacks that make you sleepy
- Rule: new monsters are added after the automatic packs, so they never move Jix's own map edits
- [ ] Final routes for the roaming bosses follow walkable ground (the pink lines are only a sketch)
- [ ] Measure the biggest fight against the limits (4 KB per room and player, about 40 messages a second)
- [ ] Watch FPS and laptop heat; if it is too heavy, use the highest number that runs smoothly
- [ ] Faraway monsters update more slowly

## Adventure parties

See the party plan file. Characters are seeded: random and procedural, the same on every screen.

## Seeding the map

- Good to seed: grass, flowers, small rocks, tree spots, camp decoration, which monsters appear where
- By hand: puzzles, bridges, bosses, jump routes, special places
- It saves size and data. It does not change FPS.
- The rules must stay fixed once something is built on top. Edited spots are protected.
- [ ] Jix says which parts of the map get seeded

## 7. Later ideas

- [ ] Recruit npcs without a party for a fee based on level
- [ ] Join a solo npc or an existing party
- [ ] Adventurers guild with npcs eating, drinking and talking
- [ ] Gear system: Jix has his own plan, do not design it before he shares it
- [ ] Class selection and items screen redesign
- [ ] Bells for melee classes, for example throwing a stone
- [ ] Proximity chat: nearby text and speech to bubbles first; real voice needs a server
- [ ] Monster names and health bars are drawn too far away
- [ ] Sharpness that lowers itself when the laptop works hard, and an automatic preset on the first visit
- [ ] Two accounts in one browser can mix up Klarealm progress
- [ ] Crystal gates: personal today, shared if Jix wants

## To check with real people

- [ ] A Klarealm fight with three or more players
- [ ] Air hockey with a friend: are rallies too long now?
- [ ] Billiards and a full bowling game with two players
- [ ] Dance TV: missing dance pictures that AJ saw
- [ ] Poison from far away: did health drop, or only the icon show?
