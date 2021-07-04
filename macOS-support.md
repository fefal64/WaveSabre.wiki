# Introduction

Branch `feature-macos` gives macOS compatibility to WaveSabre VSTs.

Currently it is only tested on this environment:

* macOS Catalina (10.15.7) running on a Mac mini late 2012, Intel i5, 16GB RAM.
* Xcode 12.4 (12D4e).
* cmake version 3.20.1.
* libgsm 1.0.19.
* `gm.dls` from Windows 10.
* Ableton Live 10 Lite.

The following project files included on branch `examples` seems to play nicely on Live:

* `Examples/Songs/Ableton/Logicoma-Bros Before Foes.als`
* `Examples/Songs/Ableton/Logicoma-Elysian.als`
* `Examples/Songs/Ableton/Logicoma-Engage.als`

Maximum CPU usage is below 28%.

# Building

* Due to licensing requirements, WaveSabre requires you to [download](https://www.steinberg.net/sdk_downloads/vstsdk366_27_06_2016_build_61.zip) and copy the VST3 SDK into the build yourself. Download, extract, and copy into the *"Vst3.x"* folder. See [this readme](https://github.com/logicomacorp/WaveSabre/blob/master/Vst3.x/README).
* Install cmake
```
brew install cmake
```
* Install libgsm
```
brew install libgsm
```
* Edit `vstgui.sf/vstgui/vstgui.cpp`. Replace (1 occurrence):
```
#include <QuickTime/QuickTime.h>
```

with

```
#include <Carbon/Carbon.h>
```
* Run cmake like this:
```
cmake -B build -G Xcode
```
* Open `build/WaveSabre.xcodeproj` in Xcode.
* Select schema `ALL_BUILD`.
* Build the project (Cmd-B or go to Project Build). By default it will use Debug configuration.
* After success, VSTs are located in `build/Vsts/Debug`. Copy all of them to `~/Library/Audio/Plug-Ins/VST`.
* Get the file `gm.dls` from a ms-windows system; the file is located at `%WINDIR%\System32\drivers`.
* Copy `gm.dls` to folder `~/Library/Audio/Sounds/Banks` in your macOS system.

That's all. WaveSabre VSTs should appear in Ableton Live under Plug-Ins / VST / User.

