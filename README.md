# SafeRefinement

A failed refinement at the Forge of Potential no longer destroys your item. You keep it at the level it had.

The odds and costs don't change. A refinement still succeeds 65% of the time, and the idol and materials are used up whether it succeeds or fails.

Each player who refines needs it: a player without the mod still loses the item on a failure. Nothing goes on the server.

## When it fails

On a failure the Forge plays no failure effect, and the message tells you, with a random taunt under it:

> Mistwalker failed to refine. Still level 4.
> *Odin saw that. He's still laughing.*

In Spanish the first line reads "Mistwalker no se pudo refinar. Sigue en nivel 4."

If a game update changes the Forge, the mod does nothing and writes an error to the BepInEx log. Failures break items again until the mod is updated.

## Install

You need [BepInExPack Valheim](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/).

Download `SafeRefinement-<version>.zip` from [Releases](../../releases), then:

- **r2modman / Thunderstore Mod Manager:** Settings > Import local mod, pick the zip.
- **Manual:** copy `plugins/SafeRefinement.dll` from the zip into `BepInEx/plugins` of your Valheim folder.

Don't run it together with another Forge of Potential mod (MySix Forge of Potential, PotentialReforged and others): they change the same code.

## Settings

`BepInEx/config/rkmax.saferefinement.cfg`, read again when you save the file:

- `Enabled` (true): turn the mod off to get vanilla refinement back.
- `FailureEffect` (false): play the Forge's failure effect on a failed try.

Taunts live in `BepInEx/config/rkmax.saferefinement.quotes.txt`, one per line, with 15 to start. Edit it while playing and the next failure uses it. Lines starting with `#` are skipped, and an empty file means no taunt.

## Build

```bash
dotnet build src/SafeRefinement -c Release -p:OutputPath=$PWD/out/
bash scripts/package.sh   # makes dist/SafeRefinement-<version>.zip
```

The build uses the game's assemblies from your Steam install (`ValheimDir`). Add `-p:Deploy=true` to also copy the DLL into your game's `BepInEx/plugins`. Valheim installed somewhere else: add `-p:ValheimDir=<path to Valheim>`. `scripts/package.sh` needs bash (Linux, macOS or WSL).

## More mods

Part of [NO fun mods](https://rkmax.github.io/valheim-no-fun-mods/), the index of my Valheim mods: each one removes something the game makes you suffer.

## Credits

Inspired by [MySix Forge of Potential](https://thunderstore.io/c/valheim/p/MysixValheimMods/MySix_ForgeOfPotential/) by MysixValheimMods: same behaviour, a failed refinement keeps the item. The code is new; none of it comes from that mod.
