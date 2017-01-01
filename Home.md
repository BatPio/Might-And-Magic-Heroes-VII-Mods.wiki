# Scripts Modding Tutorial

## Needed tools
1. Microsoft Visual C++ to compile mod dll.
1. Unreal Development Kit (UDK) 2014-02 to compile mod scripts.
1. Extreme Injector

## Preparing UDK
1. Install UDK, directory where you extract UDK is your UDK project.
1. Download "HMM7_2.2.1_UDK.zip" from my repository and extract to "Development" subdirectory in your UDK project.
1. Edit file "UDKGame\Config\DefaultEngine.ini" in your UDK project. Add to section "[UnrealEd.EditorEngine]" following enteries:
```
+EditPackages=MMH7Engine
+EditPackages=MMH7GameStub
+EditPackages=MMH7Game
```
1. You can try to recompile script using "UnrealFrontend". Now have project configured to compile mods. Don't copy recompiled packages to your game, they will not work because they use native functions.

## Running Mod
1. Run Game
1. Wait until Main Menu appears
1. Inject mod dll using Extreme `Injector`
