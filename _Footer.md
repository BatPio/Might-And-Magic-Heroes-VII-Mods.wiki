# Preparing UDK
## Adding necessary packages
```
[UnrealEd.EditorEngine]
+EditPackages=SonnyGame
+EditPackages=OnlineSubsystemUPlay
+EditPackages=MMH7Engine
+EditPackages=MMH7GameStub
+EditPackages=AkAudio
+EditPackages=MMH7Game
```

SonnyGame is my project name.

## Merging files
Set back Pawn.uc's defaultProperties from UDK's to your project's.

## Compiling
When compiling using "UnrealFrontEnd", make sure to recompile everything.