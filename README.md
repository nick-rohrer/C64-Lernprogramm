# C64 LERNPROGRAMM

<p align="center">
  <a href="_Images/start.png">
    <img src="_Images/start.png" width="22%" alt="Main menu">
  </a>
  <a href="_Images/math.png">
    <img src="_Images/math.png" width="22%" alt="Mathematics mode">
  </a>
  <a href="_Images/language.png">
    <img src="_Images/language.png" width="22%" alt="Language mode">
  </a>
  <a href="_Images/firework.png">
    <img src="_Images/firework.png" width="22%" alt="Scores and fireworks">
  </a>
</p>

## About the Program

This software was developed to support early learning in basic mathematics and the German language for young children.

I originally wrote this program for my young daughter. This public version is a slightly modified release in which I removed some personal feedback messages containing her name. Apart from these changes, the public version is identical to the original version I created for her.

I started developing the program directly on a C64 Ultimate. Later, as the program grew larger and more complex, I moved development to a Windows PC using C64 Studio. I kept the original Commodore 64 BASIC V2 syntax throughout the project. C64 Studio's include directives and comments are used for source code organization and documentation; they are not part of the compiled PRG files. This also helps keep the resulting programs as small as possible. I also used DirMaster to create and manage the D64 disk images.

## Requirements

To run the program, you need a C64, a C64 Ultimate or a C64 emulator. For more information about recommended acceleration settings, see **Performance and Compatibility**.

Simply run `START.prg` from the D64 disk image available under **Releases**.

### Building from Source

If you build the program yourself, the following PRG files must be added to a D64 disk image:

- `START.prg`
- `MATH.prg`
- `LANGUAGE.prg`

You also need to generate the REL files containing the vocabulary used by the `LANGUAGE` module.

The easiest way to do this is by using the three small generator programs:

- `GEN-NOUNS.prg`
- `GEN-ADJECTIVES.prg`
- `GEN-VERBS.prg`

Build these programs from their respective project files and add them to the same D64 disk image as the three main modules. Then run the generators to create the required REL files.

Once the REL files have been generated, the generator programs can be removed from the D64 disk image.

## How the Program Works

The program consists of three separate PRG files (modules): `START.prg`, `MATH.prg` and `LANGUAGE.prg`. Since the `LANGUAGE` module contains exercises specifically designed for learning German, the entire user interface is in German.

The source code is organized into three main modules, separate data generator programs and multiple include files. This structure keeps the individual modules organized and maintainable. Shared routines and functionality are separated into include files and included where needed. The include files are not separate runtime modules and are not intended to be built individually.

The `START` module acts as the program's entry point. It prepares the C64 environment for the other two modules. For example, the character set is copied to RAM, and certain characters (such as the German umlauts ä, ö and ü) are replaced with custom characters.

If either of the other modules is started directly, the program automatically switches to the `START` module first.

### Program Settings

The `START` module also provides a settings menu where various program options can be configured. These include the operand and result limits for the mathematics exercises, as well as options for timing, acceleration and score saving.

The setting **"Beschleunigung ausgleichen"** is intended for use with warp mode. It ensures that the selected acceleration factor is taken into account when calculating the time spent in each exercise mode.

Under certain circumstances, warp mode can cause repeated input detections. If you encounter this issue, enable **"Mehrfacheingaben verhindern"**. This setting changes the input-detection logic to prevent multiple inputs from being registered.

Neither of these settings needs to be enabled when using a SuperCPU or the C64 Ultimate's CPU boost mode.

### Mathematics

The `MATH` module contains the mathematics exercises.

Each equation consists of two operands. The program ensures that all results are non-negative integers, preventing negative and fractional results.

There is a separate mode for each of the four basic arithmetic operations (addition, subtraction, multiplication and division), as well as a random mode that combines all four operations.

### German Language

The `LANGUAGE` module contains various exercises involving nouns, adjectives and verbs.

Each word category contains 115 entries, from which the program randomly selects words. The user only needs to read the displayed words and select the correct answer. No writing skills are required.

The **noun mode** asks the user to assign the correct definite article (der, die or das) to randomly selected nouns. The answer is selected using keys 1–3.

The **adjective mode** asks the user to identify the correct degree of comparison (positive, comparative or superlative), also using keys 1–3.

Finally, there are several **verb modes**. In these exercises, the user has to identify the correct conjugated form of randomly selected verbs. There are five modes covering different tenses:

- Simple present (Präsens)
- Simple past (Präteritum)
- Present perfect (Perfekt)
- Simple future (Futur I)
- Random mode

### Scores and End-of-Mode Animations

Each mathematics and language mode has its own high-score table, which can be saved to disk. To save scores, the D64 image or disk must be writable. Saved scores are retained between sessions.

If the corresponding setting is enabled, scores are automatically saved when exiting a module. They can also be saved manually via the module's main menu. In addition, corrupted or incorrectly sorted score entries are automatically corrected when starting a module.

At the end of each mode, the current scores are displayed, followed by a small fireworks animation and a short message to mark the end of the exercise.

## Performance and Compatibility

Since the entire program is written in BASIC, it can also run on original C64 hardware. However, execution at the standard CPU speed is very slow.

The program was specifically designed for more modern C64 environments, such as the C64 Ultimate with its CPU boost mode, and the VICE emulator with its SuperCPU emulation. I therefore strongly recommend running the program in an accelerated C64 environment.

Several settings are available through the `START` module's settings menu to accommodate different acceleration methods.

The simplest approach is to use a SuperCPU or the C64 Ultimate's CPU boost mode. These methods accelerate execution without interfering with the C64's internal BASIC timing.

The program can also be used with warp mode, as provided by emulators such as VICE. In this case, use a speed multiplier that your machine can maintain consistently. Otherwise, time measurements within the exercises may become inaccurate.

To help verify the timing configuration, the settings menu also includes a small speed test. Simply start the test and check whether the displayed seconds are counted accurately.

Apart from time measurement, the other time-sensitive feature is the cursor blinking during number input.

The program has been tested with various VICE configurations and on the C64 Ultimate, both with and without JiffyDOS. In general, the program is compatible with JiffyDOS.

**Important note for C64 Ultimate users running JiffyDOS:** Make sure that *Badline Timing* is disabled. Otherwise, the program may encounter errors when loading or saving data from disk.

The *SuperCPU Detect* setting can be either enabled or disabled; the program should work correctly in both configurations.

## Building the project

The project consists of several PRG modules, as well as SEQ and REL data files. The `START` module acts as the main entry point and prepares the C64 environment before the other modules are loaded.

After compilation, the post-build steps update the D64 disk image using VICE's `c1541` utility. This disk image is also used as the runtime environment.

For development, I configured VICE separately using its startup parameters to automatically boot the `START` module from the D64 image in the build directory. This allows me to test the complete program with all required modules and data files available.

C64 Studio's built-in emulator launch functionality is not used in this setup, since the program is designed to run from the complete disk image rather than from individual PRG files.

The build events use a Windows environment variable named `VICE_DIR`, which points to the directory containing `c1541.exe` (included with the VICE emulator).

If you download the project, you will need to create this environment variable on your system or modify the build event commands to point to your own `c1541.exe` location.

## Acknowledgements

The fireworks animation was inspired by a video created by N3rdroom on YouTube: [C64 Basic - ein digitales Feuerwerk auf dem C64](https://www.youtube.com/watch?v=Bc_4hgeVmEg).

The animation in this program is my own implementation in Commodore 64 BASIC, incorporating some ideas and concepts from the original video.

## Releases

The latest release includes the ready-to-use D64 disk image and accompanying documentation.

- Download: [Lernprogramm v1.0](https://github.com/nick-rohrer/C64-Lernprogramm/releases)
- Included files: D64 disk image, README.txt and LICENSE.txt.

## Feedback and Bug Reports

If you encounter a problem or have a suggestion, please report it via [GitHub Issues](https://github.com/nick-rohrer/C64-Lernprogramm/issues).