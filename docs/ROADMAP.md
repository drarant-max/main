# Roadmap: The Lion War in The Ivalice Chronicles

**Goal:** play the content of *The Lion War* (TLW), the PS1 mod from FFHacktics, inside the 2025 PC remaster,
*Final Fantasy Tactics: The Ivalice Chronicles*.

Researched 2026-12-26. Tools and mods in this scene change weekly, so recheck versions before starting a phase.

## The short version

1. **The original patch can't be applied to the remaster.** TLW is a set of byte changes to the US PS1 disc. The
   remaster is a rebuilt Windows game, so content has to be converted and custom code rewritten.
2. **Someone has already ported TLW's successor.** *Ivalice ReMixed* brings *The Lion War ReMixed* to the remaster. It
   is a public beta (0.9.123 on 2026-12-25). ReMixed is built on TLW 2.031, but it also rebalances jobs, abilities,
   items and battles.
3. **Most of TLW's headline features already exist in the remaster or in other mods.** What's left is a short list:
   Ashley Riot, two custom battles, the Treasure Wheel and some smaller changes.

**Recommendation:** try Ivalice ReMixed first. If you want TLW without ReMixed's rebalance, build a small add-on that
fills the gaps. Don't start a full port from zero.

## Decision to make first: which Lion War?

| | A. Ivalice ReMixed | B. TLW add-on (new work) | C. Full port from zero |
|---|---|---|---|
| What you get | TLW content plus ReMixed's rebalance, new side chapters and options | The remaster's own balance plus TLW's extras | Everything in TLW, rebuilt |
| Work | Install and play | Phases 1 to 6 below | Repeats work others have published |
| Main risk | It's a beta: expect bugs | Needs permission and Windows testing | Unlikely to be finished |
| Pick it if | You want to play soon | You dislike the rebalance, or want to make a mod | Not recommended |

A and B probably can't run together: both add Balthier and Luso in their own way. I found no statement either way.

## What TLW has, and where it stands

| TLW feature | In the remaster today | Left to do for B |
|---|---|---|
| War of the Lions-style script | Built in; the script is based on that version | Nothing |
| Sound novels (3 of 4 in TLW) | Built in, all four, in English | Nothing |
| Bigger roster (20, up to 30 with the bench) | Built in; 50 slots plus 4 for guests | Nothing |
| New Game+ | Built in | Check what carries over compared with TLW |
| PSP events and items, Balthier, Luso | *WotL Restoration* mod | Use it as a dependency |
| Rendezvous battles as single player | *WotL Restoration*, from 3.0 | Use it; loot comes at the end of the fight, not from a wheel |
| Dark Knight as a generic job | *Dark Knight & Onion Knight (Generic)* mod | Compare its skills with TLW's |
| Ashley Riot (replaces Luso in TLW) | Only in Ivalice ReMixed, in ReMixed's version | **Build** |
| Mirror Match and Of Vagrants battles | Only in Ivalice ReMixed | **Build** |
| Treasure Wheel | Only in Ivalice ReMixed | **Build** (optional) |
| Ramza's added Ultima abilities | Not found | **Build** |
| Other story and quality-of-life changes | Unknown; I found no complete list | **List in phase 1** |

## Phases (path B)

Sizes are relative: S, M, L. Each phase ends with a check you can see in the game.

### Phase 0: Play what exists (S)
- Install Reloaded-II, the FFT Mod Loader, Event Instruction Upgrade and Ivalice ReMixed.
- Start a new game and play into chapter 1. The mod keeps its own save folder by default.
- **Done when:** you can say whether ReMixed's version is what you wanted. **If yes, stop here** and send its author
  bug reports instead.

### Phase 1: Permission, setup and a real content list (M)
- Ask the TLW team on FFHacktics for permission to publish a port. Their rules, as quoted in search results: no
  uploads outside FFHacktics without permission, and credit is required. ReMixed's author approved Ivalice ReMixed;
  that doesn't cover TLW.
- On a Windows PC, gather: the Steam game, your own US PS1 disc image (SCUS-94221), the TLW 2.031 patch, Python 3.11+
  and the .NET 9 SDK.
- Build the TLW disc with the Event Instruction Upgrade's `tools/eiu.py patch`, then run `scan` on it. The tools are
  written for any PS1 hack but have only been tested with ReMixed, so TLW may expose gaps.
- Compare TLW with the unmodified disc. List every scene, battle, character, ability and item that differs.
- **Done when:** the "Unknown" row above is replaced by a counted list, and each entry is marked keep or drop.

### Phase 2: Stable base (S)
- Install WotL Restoration, then the Dark Knight mod, in that load order. Add no code of your own yet.
- Create an empty mod of your own that depends on the FFT Mod Loader.
- **Done when:** a new game reaches chapter 2, and Balthier, Luso and one Rendezvous battle work from later saves.

### Phase 3: One battle, end to end (M)
- Port **Of Vagrants** alone: scene, text, enemy setup, and how it's unlocked and started.
- It's the best first test because Ivalice ReMixed has the same battle working, which gives you something to compare.
- Text is the awkward step: the event tools don't put lines into the game, so that part goes through FF16Tools.
- **Done when:** the battle starts, plays, ends and returns to the map without a crash. **If this stalls, reconsider
  path A** before spending more.

### Phase 4: Ashley Riot (L)
- Port the join scenes, then the job, skills and equipment, then the sprite and portrait.
- PS1 sprites can't be dropped in: the remaster uses another format at twice the size. *FFT Sprite Porter* converts
  sheets but doesn't change portraits.
- My suggestion is to keep Luso and add Ashley, rather than replacing Luso as TLW does.
- **Done when:** Ashley joins, survives a save and reload, and shows the right face in every menu.

### Phase 5: The rest of the list (L)
In this order, stopping wherever you're satisfied:
1. Ramza's Ultima abilities (S to M).
2. Mirror Match (M). It copies your party, which needs C# code as well as an event.
3. Other kept items from phase 1.
4. Treasure Wheel (L). It's custom menu work, and WotL Restoration already hands out the loot.

### Phase 6: Full playthrough and release (L)
- Play the whole game once with the add-on, and once more in New Game+.
- Publish only with the TLW team's permission. Include credits, and no game files, disc data or TLW patch.
- **Done when:** a stranger can install it from the page's instructions alone.

## Risks

| Risk | What to do |
|---|---|
| TLW's team says no, or doesn't answer | Keep it private, or publish only original work |
| A game update breaks code mods | Keep code small, prefer data files, note the game version each release was tested on |
| Too many different sprites in one battle looks wrong (a known WotL Restoration issue) | Limit the variety of enemies in ported battles |
| Two mods change the same thing | Fix the load order in phase 2 and retest it every phase |
| Classic mode | Leave it out: the event upgrade supports enhanced mode only |

**How long?** I can't give an honest total until phase 1 produces the list. For scale: Ivalice ReMixed's notes begin on
2026-11-02, its first Nexus release was 2026-11-14, and by its own count it was 80% done on 2026-11-29. It's tagged
AI-assisted and is a much larger job than path B. Its slowest part was testing: only 26% of its gameplay checks had
been seen working in the game by then.

## Working with AI tools

- The FFT Mod Loader's repository states that AI tools may not read or work on it. Install and use the loader
  normally, but don't point an AI assistant at that repository.
- Ivalice ReMixed's original code and the Event Instruction Upgrade are under the MIT license. Material derived from
  ReMixed or the game isn't covered by it.

## How sure this is

- **Read directly:** source and documents of Ivalice ReMixed and the Event Instruction Upgrade, the Dark Knight mod's
  source, and the mod-making guide.
- **From search results only:** everything about TLW's features and rules, WotL Restoration and FFT Sprite Porter.
  FFHacktics and Nexus block automated readers, so check those pages yourself before relying on a detail.
- **Not tested:** nothing here has been run in the game.

## Sources

- The Lion War: [2.0 thread](https://ffhacktics.com/smf/index.php?topic=12780.0),
  [2.031 download and rules](https://ffhacktics.com/smf/index.php?topic=12767.0),
  [resources](https://ffhacktics.com/smf/index.php?topic=12781.0),
  [staff to credit](https://ffhacktics.com/smf/index.php?topic=12312.0)
- The Lion War ReMixed: [thread](https://ffhacktics.com/smf/index.php?topic=13178.0)
- Ivalice ReMixed: [Nexus](https://www.nexusmods.com/finalfantasytacticstheivalicechronicles/mods/187),
  [source](https://github.com/thomasjteachey/ivalice-remixed-public)
- Event Instruction Upgrade: [Nexus](https://www.nexusmods.com/finalfantasytacticstheivalicechronicles/mods/186),
  [source](https://github.com/thomasjteachey/eiu-ivalice-chronicles)
- WotL Restoration: [Nexus](https://www.nexusmods.com/finalfantasytacticstheivalicechronicles/mods/33)
- Dark Knight & Onion Knight (Generic): [source](https://github.com/cipherxof/FFTGenericJobs)
- FFT Sprite Porter: [Nexus](https://www.nexusmods.com/finalfantasytacticstheivalicechronicles/mods/159)
- FFT Mod Loader: [Nexus](https://www.nexusmods.com/finalfantasytacticstheivalicechronicles/mods/4),
  [guide to creating mods](https://nenkai.github.io/ffxvi-modding/modding/creating_mods_fft/)
- Sound novels in the remaster:
  [RPG Site interview](https://www.rpgsite.net/interview/18331-heres-why-balthier-luso-are-absent-from-final-fantasy-tactics-the-ivalice-chronicles-why-sound-novels-made-it-in-at-last)
