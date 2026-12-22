---
title: Home
---
::: {wrapper="1" alt="Freedoom Screenshot" float="right" link="screenshots.html"}
![](img/screenshots/tn_p1_3.jpg)
:::

The Freedoom project aims to provide all the content needed to form a
complete, entirely
[free/libre](https://www.gnu.org/philosophy/free-sw.html) game for the
*Doom* engine. It is designed to be compatible with most custom levels,
music, graphics and other modifications (\`\`mods'') made for the
original *Doom* games by *Doom* fans and artists over the decades.

For more information, please see the [What is Freedoom?](about.html)
page.

## Project News {#_project_news}

### [2024-01-29: Freedoom 0.13.0 released](#freedoom-0.13.0)[]{#freedoom-0.13.0} {#_2024_01_29:_freedoom_0_13_0_released}

#### General {#_general}

- Improved vanilla compatibility.

  - Boom features removed.

  - Hall of mirrors greatly reduced.

  - Visplane overflows fixed.

  - Savegame buffer overflow errors remain.

#### Levels {#_levels}

- Relevant Eureka warnings fixed.

- New levels E1M9, E2M2, E2M3, E2M4, E2M7, E2M8, E3M5, MAP07, MAP21 and
  MAP27.

- Various level renames.

- Numerous vanilla fixes and aesthetic modernizations.

- Fixed and standardized secret exits.

#### Manual {#_manual}

- French and Spanish translations.

- Sections added to highlight project mandate and additional
  accessibility options.

#### Misc {#_misc}

- Adds automatic labeling to pull requests.

#### Monsters {#_monsters}

- New minigunner.

- The hatchling, which replaces the deadflare.

- The matribite, which replaces the summoner.

- The octaminator, which replaces the dark soldier.

#### Music {#_music}

- Lots of new music including most of FreeDM music.

#### Sounds {#_sounds}

- New boss brain sounds.

#### Visuals {#_visuals}

- Colorblind-friendly keys and key indicators.

- Various revisions to sprites and textures.

- Improved kerning for menu text.

#### Weapons {#_weapons}

- Improved weapon sprites generally.

- SSG replacement restored to updated take on older version.

- Revised polaric energy weapon.

- Double-barreled shotgun flash timing bug fixed in built-in DeHackEd.

#### Textures {#_textures}

- Esa Repo (Espi)'s old STAR\* textures are now included under ESPI\*.

- A STARBR1 texture is now included as a counterpart to STARBR2.

- Numerous additional grey and METAL2-based textures also available.

- Boss brain wall found to have Hexen resources and was re-done.

- Wolfenstein replacements completely redone, designed to work as
  seamlessly with other textures as possible. A few are also added.

### [2019-10-22: Freedoom 0.12.1 released](#freedoom-0.12.1)[]{#freedoom-0.12.1} {#_2019_10_22:_freedoom_0_12_1_released}

#### General {#_general_2}

- The HTML documentation (eg, NEWS and README files) are generated with
  a style based on *Freedoom*'s own website, rather than the default
  AsciiDoc styling.

- *Phase 2*'s internal DEMO1 has been replaced, thanks to some odd
  vanilla quirks that could cause it to desync in some (but not all)
  conditions.

#### Levels {#_levels_2}

- The sailor monster type is formally banished from *Freedoom*'s own
  levels, and remaining uses of it were removed.

#### Manual {#_manual_2}

- Incongruities between the actual game and manual have been fixed.

#### Build system {#_build_system}

- The `make` `install` targets have been consolidated to behave more
  similarly to how the pre-built zip distributions are: a split between
  *FreeDM* and *Phase 1+2*, rather than installing each of the tree
  IWADs independently (and thus getting their own /usr/share/doc
  directories, for instance).

### [2019-10-10: Freedoom 0.12.0 released](#freedoom-0.12.0)[]{#freedoom-0.12.0} {#_2019_10_10:_freedoom_0_12_0_released}

#### General {#_general_3}

- We now have a manual rendered to beautiful PDF format. Thanks to Simon
  Howard, the project's founder.

- A strong focus on vanilla compatibility has been sought for this
  release. Most, if not all, levels should work now.

- *Final Doom* compatibility de-emphasized. Where it creates conflicts
  with *Doom II* mods or texture definitions, we prefer the *Doom II*
  side of things. *Final Doom*-specific maps and mods may never look
  completely right in *Freedoom*, as a result.

#### Levels {#_levels_3}

- *FreeDM* has seen a major overhaul, with most maps being modified,
  with new additions and removals of the weaker levels. It now benefits
  from the use of Aquatex and Egyptian textures in some of its levels,
  giving a more vibrant feel than before.

- *Phase 1* gets a lot of mapping love in this round, fleshing out the
  levels and tweaking difficulty levels so easy, normal, and hard are
  all accounted for. There is a new C3M5 by Mortrixs.

- *Phase 2* MAP01 saw an overhaul, simplifying its design in significant
  ways to improve the flow around the level.

- Two maps in *Phase 2* were replaced due to being recreations of *Doom
  II* maps. Jayexetee and GooseJelly get credits for the new ones, in
  MAP06 and MAP26.

- Maps in *Phase 2* in general have had some slight re-arrangement based
  on difficulty levels and themes. A new MAP06 by Jayexetee is included,
  the old one taking the MAP18 slot.

- All levels are now guaranteed to have co-op and deathmatch starts.

#### Graphics {#_graphics}

- New power-up (stealth, overdrive, and ultra-overdrive) sprites.

- New necromancer (arch-vile) sprites by Urric.

- Some weapon and ammo sprites have been tweaked and improved.

- Completed and enhanced set of *Evilution* and *Plutonia* textures.

- New skull-switches by MissLav.

- New SKY4 based on an astronomy photograph.

- Tweaked player sprites and HUD face by Ferk.

#### Music {#_music_2}

- New tracks in C1M2, C2M3, C2M8, MAP03, MAP12, MAP22, MAP25, MAP26,
  MAP27, DM03, DM06, DM09, DM17, DM24, DM31, and DM32.

- All files in-tree have been renamed from **.mus to**.mid. The file
  format must always be MIDI. This makes it easy on music composers to
  actually work with the files.

#### Unix script and metadata {#_unix_script_and_metadata}

- Metainfo (formerly appdata) and desktop files have been brought up to
  the latest standard specifications and recommendations, using
  reverse-DNS for the project identifier, and a self-evaluated content
  rating.

- The launch shell-script changed the `PORT` environment variable to
  `DOOMPORT` to avoid conflicts with the genericly-named `PORT`. It also
  builds a sensible default `DOOMWADPATH` environment variable to assist
  ports that do not have a hard-coded fallback.

- The script no longer tries to look for `boom`, `zdoom`, nor `prboom`
  by default, as these are ports no longer maintained.

#### Build system {#_build_system_2}

- Freedoom's build system now has a hard dependency on Python 3, in
  anticipation of Python 2's end-of-life.

- We have moved from ImageMagick to Pillow, a Python library for
  graphics manipulation. It provides faster build times as well as API
  stability.

- GIF files have been replaced with PNG files. True PNG file format
  transparency is used instead of a cyan background.

- `ASCIIDOC` and `ASCIIDOC_MAN` variables have been added to the
  Makefile to control the AsciiDoc implementation used to generate HTML
  and man page files.

### [2017-07-18: Freedoom 0.11.3 released](#freedoom-0.11.3)[]{#freedoom-0.11.3} {#_2017_07_18:_freedoom_0_11_3_released}

This point release is only to allow building from source with
[DeuTex](https://github.com/Doom-Utils/deutex) 5.0, and thus is
considered unnecessary for any purpose other than distribution
packaging. There are no level, sprite, sound, music, or other asset
changes from 0.11.2.

### [2017-03-15: Freedoom 0.11.2 released](#freedoom-0.11.2)[]{#freedoom-0.11.2} {#_2017_03_15:_freedoom_0_11_2_released}

Solving a few more issues found in the previous release, this point
release is more dry than the last one, but we hope that it just refines
the game to make it better than before.

- Missing multiplayer starts have been added to several levels. No map
  should be lacking anymore.

- A few mapping errors were repaired by changing sector heights.
  Speedrunners can better appreciate smooth flow through the levels.

- Easy and normal difficulty levels have been tweaked.

- Par times for *Phase 1* have been added.

- Cleaned up title screen using the *Freedoom* font for *Phase 1* and
  *Phase 2* on screen.

### [2017-02-22: Freedoom 0.11.1 released](#freedoom-0.11.1)[]{#freedoom-0.11.1} {#_2017_02_22:_freedoom_0_11_1_released}

We've had quite a good reception for 0.11 and are thankful to everyone
sending feedback, both praise and criticism, we use it all for improving
Freedoom further! This point release repairs a few deficiencies found in
the 0.11 release, and adds new resources.

- 1% armor bonus pickups are recolored from red to green. They were too
  easily confused for health pickups.

- New *TNT: Evilution*-compatible textures.

- New pain bringer and pain lord sprites, replacing old concept
  art-derived ones.

- A few map errors are fixed, including misaligned textures, leftover
  Boom specials, and it should no longer be possible to get stuck
  between a rock and a tree in *Phase 1* C1M1.

- Brand new *Phase 1* C3M1, replacing an old *Doom*-inspired level.

- Widescreen statusbar for ZDoom was removed. This created
  incompatibility with some mods, and mod compatibility is prefered over
  visual enhancements.

- Fixed intermission text after using the secret exit in *Phase 2*
  MAP31, where obituary texts were incorrectly displayed instead.

- More new music tracks, providing better vanilla compatibility.

### [2017-02-16: Freedoom 0.11 released](#freedoom-0.11)[]{#freedoom-0.11} {#_2017_02_16:_freedoom_0_11_released}

Another year, and one of *Freedoom*'s biggest updates has arrived! One
of the major developments we've had is the elimination of Boom as the
target engine for game support. While we are aiming for an eventual
compatibility with Vanilla *Doom*, *Freedoom* should presently run on
any limit-removing engine, which is nearly all of them.

- Lots of new music.

- New levels, including C1M1 kicking off *Phase 1*.

- Aquatex: over 200 new textures for mappers to use.

- New intermission screens.

- Some new weapon sprites: new pistol, new pickups.

- New medkit and armor pickup sprites.

- New project logo. 😀
