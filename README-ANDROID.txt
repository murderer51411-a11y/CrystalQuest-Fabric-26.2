ELEMENTAL QUEST MOD - MINECRAFT JAVA 26.2 / FABRIC
================================================

IMPORTANT
---------
This is a STARTER PROJECT ZIP, not a compiled JAR.
It registers three peaceful collectible relic items:
- elementalquest:ember_relic
- elementalquest:storm_relic
- elementalquest:frost_relic

The five-level quest system, unlockable non-combat abilities, particles and sounds
are NOT implemented in this starter yet. Do not treat this ZIP as a finished mod.

BUILD REQUIREMENTS
------------------
- Minecraft Java 26.2
- Fabric Loader 0.19.3 or compatible 26.2 release
- Fabric API 0.161.2+26.2
- Java 25
- Gradle 9.5.1 or compatible version supported by Fabric Loom

ANDROID / GITHUB
----------------
1. Extract this ZIP on your phone first.
2. Upload the CONTENTS of the extracted folder to the ROOT of your GitHub
   repository (not the outer folder itself).
3. Keep your existing .github/workflows/build.yml workflow.
4. The workflow must run Gradle from the repository root. If it only unzips
   ZIP files, update it so it runs `gradle build` after the project files
   have been uploaded and extracted.
5. In GitHub, open Actions and run your Fabric build workflow.
6. If the build succeeds, download the generated artifact ZIP and extract it.
7. The mod JAR will be inside build/libs.

IN-GAME TEST
------------
After a successful build, put the JAR in the mods folder of a Minecraft 26.2
Fabric profile that also has Fabric API installed.
Use commands to obtain the items:
  /give @s elementalquest:ember_relic
  /give @s elementalquest:storm_relic
  /give @s elementalquest:frost_relic

This starter has no combat features. Back up your world before testing any mod.
