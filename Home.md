# Scripts Modding Tutorial
Engine of Might & Magic® Heroes 7 is Unreal Engine, much of game logic is written in unreal script. I have extracted scripts from game. Much of them contains native function, what makes to reuse them, but most of AI scripts is native functions free. This project is try to made possible scripts modding.

## Needed tools
1. Microsoft Visual C++ to compile mod dll.
1. Unreal Development Kit (UDK) 2014-02 to compile mod scripts.
1. Extreme Injector [download](http://www.extremeinjector.com)

## Preparing UDK
1. Install UDK, directory where you extract UDK is your UDK project.
1. Download "HMM7_2.2.1_UDK.zip" from my repository and extract to "Development" subdirectory in your UDK project.
1. Edit file "UDKGame\Config\DefaultEngine.ini" in your UDK project. Add to section `[UnrealEd.EditorEngine]` following enteries:
```
+EditPackages=MMH7Engine
+EditPackages=MMH7GameStub
+EditPackages=MMH7Game
```
1. You can try to recompile script using "UnrealFrontend". Now have project configured to compile mods. Don't copy recompiled packages to your game, they will not work because they use native functions.
1. Try write Your own mod [[your mod|AI-Mod]] :)
