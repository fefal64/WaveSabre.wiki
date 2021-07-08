# Motivation.

First time I know about Logicoma (and later WaveSabre) was watching the steaming of [Revision 2018 Logicoma Concert](https://youtu.be/aL0FIHRrCw4), and I felt in love.

After discovering that the _source code_ of all those songs were located in branch `examples` of the official WaveSabre GitHub repository, I needed to take a deep look of all those stuff.

But WaveSabre VSTs were only available for Windows, sons grew and they do not let me use they powerful gaming machines anymore. Here was me, underpowered PC laptops and my beloved Mac mini.

Some fun was waiting for me.

# Architecture overview.

WaveSabre contains more than one software artifact. I will focus on their VSTs plug-ins, that are required to compose music on a DAW.
Later you can convert your composition to a form better suitable for 64k scene demos, which is WaveSabre main target.

WaveSabreCore implements the instruments and effects, and that code is shared between VSTs and the player runtime for the 64k demo. So the restriction here is that the generated object code must be really small.

WaveSabreVstLib contains a custom VST plugin framework used by all WaveSabre VSTs.

`Vsts/` contains 13 VST Plug-ins, some of them deprecated, but none of them ignored here.

# GSM stuff.

The main concern about porting WaveSabre to other platforms was the GSM encoder (a proprietary Microsoft embrace-extend-extinguish version), that is available by default in Windows. But this encoding is also available in Apple AudioToolbox framework, with a caveat: only for decoding.

FFmpeg libavcodec can handle the propietary MS GSM variant:
* Using libgsm (encoding and decoding).
* Using the Apple AudioToolbox framework (only decoding).

So if we want to stay small, the best option is use Apple AudioToolbox, so this stuff could also be used in the player runtime in case somebody wants to use WaveSabre in a 64k demo for Mac.

For the VST, using libgsm for encoding is the only way.

Source code of libavcodec was extremely useful to understand AudioToolbox and libgsm usage.

GSM decoding and encoding is used in the following VSTs:
* Thunder
* Specimen

# SoundFonts

Adultery sound generator uses an already installed [SoundFont](https://en.wikipedia.org/wiki/SoundFont) in Windows for General Midi support (`gm.dls`). macOS also has a default SoundFont installed for [DLSMusicDevice](http://blog.synthesizerwriter.com/2017/01/using-apple-general-midi-dls-sound-bank.html), but that will sound very different than the one used in Logicoma compositions.

The solution is to grab a backup of `gm.dls` from a Windows system and copy it in a known folder. (macOS has a designated folder for SoundFonts).

So that's all. I only have to load into memory the file `~/Library/Audio/Sounds/Banks/gm.dls`.

# Platform dependent code.

By now, I use `#ifdef` pre-processor directives to isolate platform dependent code.
* `#ifdef _WIN32` for Windows.
* `#ifdef __APPLE__` for macOS (but also por iOS).
* `#ifdef HAVE_LIBGSM` for non Windows systems with libgsm installed.

In `CMakeLists.txt` there is also plaform-dependent configuration:

* `if(MSCV)` for Microsoft Visual C++ (Windows).
* `if(APPLE)` for Apple targets (macOS, iOS, etc.).

# Build system.

For now, the macOS port only supports VSTs, so the main `CMakeList.txt` was modified to only build all modules if target is Windows.

An explicit `set (CMAKE_CXX_STANDARD 11)` was required also to tell Xcode that this stuff is C++ 11.

In `Vsts/CMakeLists.txt` the following changes were introduced:
* Detect libgsm presence and add as dependency on all VSTs if available.
* Add Carbon, Cocoa and AudioToolbox frameworks as dependencies on all VSTs.
* Add all *.png files as resource files in every VST bundle, so they can be used in CBitmap.
* Isolate specific MSVC configuration and specific Xcode configuration.
* Add specific Xcode configuration for VST plugins; inspired by [cmake-vst](https://github.com/gmoe/vst-cmake) project, which is simple enough. New file `Data/Info.plist.in` was added.
* Setting `XCODE_ATTRIBUTE_USE_HEADERMAP YES` was required because clang compiler seems not to look in the same folder as the .cpp file the header file is #included. This is a kludge.
* Add `-all_load` to solve the issue that unused library symbols are not included in the VST bundle, and so the VST entry point `VSTPluginMain`, which is included only in WaveSabreVstLib.

# VSTGUI.

Usage of VSTGUI also required some modifications:
* vstsdk contains a reference to `Quicktime.h`, which is not available anymore. Required definitions can be found in `Carbon.h`. So a hand made modification is required in the vstsdk source code.
* For image files, we use the filename instead of a resource identifier. Using resource identifiers in macOS will require a filename with the pattern `"bmp%05d.(png|bmp|jpg|pict)"`.
* VSTs targeting macOS 64bit, requires the use of CNewFileSelector instead of CFileSelector. So the change was made for both platforms. For the VST Editor that use now CNewFileSelector it is required to implement CBaseObject, so it can receive `notify()` messages when the file is selected.
* VSTGUI does not offer alert message facilities, so the macOS equivalence of a win32 MessageBoxA() was included.
* Extra VST SDK code was required for macOS: `cocoasupport.mm` (yes, Objective-C; no problem) and `cvstguitimer.cpp`.
* For Windows, the Extra VST SDK code is `winfileselector.cpp`. This also requires `#define _WIN32_WINNT` to `0x0600` in `vstgui.h`, because of the redefinition in `winfileselector.cpp`. Did not find any other way to fix this; `CNewFileSelector` is implemente with Vista file selector.

# Windows legacy.

Audio samples are stored in the binary serialization of the VST configuration (chunks in VST terminology).

Some data structures used in the binary format are defined in the Win32 API header files. Equivalent data structures were defined in the new file `Win32defs.h` to make the compiler happy.

# TODO.

Somebody must do something about this:
* Add decoding with libgsm for other platforms.
* Port the player.

# Other ports.

Let me die! I didn't get noticed that the [Alkama fork](https://github.com/alkama/WaveSabre/commit/4dd79e2a6175e0e9d2c87278a72ad0d00131b20b) had also some work in progress. 