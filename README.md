# PetProtect (UNOFFICIAL)

Independent Fabric 1.20.1 backport of [PetProtect by sylvxa](https://modrinth.com/mod/petprotect), based on the [1.21.1 multiloader source](https://github.com/sylvxa/petprotect/tree/b5a6b3b4f1941e937dad735afcb204119e8c2906). The MIT license and original attribution are included.

## Install

Use Java 17 or newer, Fabric Loader 0.16.14 or newer and Fabric API for Minecraft 1.20.1. Install on the server or in a single-player instance. Remote clients do not need the mod.

## Settings

Edit config/petprotect.json and run /petprotect reload as a level 4 operator. Back up your config before editing.

- prevent_pet_damage defaults to true. Protects owned TamableAnimal entities such as wolves, cats and parrots.
- only_prevent_players defaults to false. Enable to allow non-player damage. Death protection remains a separate setting.
- prevent_pet_death defaults to true. Restores full health after otherwise lethal damage when protection applies.
- apply_totem_effects defaults to false. Enable to clear existing effects and grant regeneration, absorption and fire resistance on rescue.
- prevent_pet_attack defaults to true. Suppresses owner-related targeting of players.
- allow_owner_damage defaults to false. Enable to let owners damage their pets.
- ignore_creative defaults to true. Creative players bypass protection.

Horses use a different class and are outside this mod's scope. Other mods may implement custom pet or damage systems.

## Build

Run gradle build with Gradle 8.14.3 and JDK 21. The release JAR targets Java 17. This backport hooks the 1.20.1 Entity invulnerability method and checks player targets explicitly.

AI tools assisted with porting, testing, icon design and documentation.
