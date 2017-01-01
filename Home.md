# Scripts Modding Tutorial

## Needed tools
Microsoft Visual C++ to compile mod dll.
Unreal Development Kit (UDK) 2014-02 to compile mod scripts.

## Preparing UDK
Install UDK, directory where you extract UDK is your UDK project.
Download "HMM7_2.2.1_UDK.zip" from my repository and extract to "Development" subdirectory in your UDK project.
Edit file "UDKGame\Config\DefaultEngine.ini" in your UDK project. Add to section "[UnrealEd.EditorEngine]" following enteries:
+EditPackages=MMH7Engine
+EditPackages=MMH7GameStub
+EditPackages=MMH7Game
Now You can recomile script using "UnrealFrontend". Don't copy them to your game. 

## Installing Mod
1. Copy dll
2. Copy mod u 

## Running Mod
1. Run Game
2. Wait until Main Menu appears
3. Inject mod dll
