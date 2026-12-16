# UltimateHearts (stage 1) - Minecraft 1.21.11, NeoForge 21.11.48
By KingYashi. NOT YET COMPILED: the GitHub build is its first compile.

## Build
Push this folder to a GitHub repository. Actions > Build > download the "ultimatehearts" artifact.
Or locally with JDK 21: `gradlew clean build` -> build/libs/ultimatehearts-1.0.0.jar

## Commands
/uh hearts, info <heart>, owner <heart>, use <heart> <1|2>, transfer <player> <heart>
Admin: /uh give <player> <heart>, revoke <heart>, registry

## Rules
Ownership lives in world data. Killed by a player: hearts go to the killer.
Other deaths: hearts drop; right-click to claim. Copies of an item have no power.

## Not included yet
5 bosses, boss rewards, GUI, keybinds, config files, separate database, remaining /uh commands.
