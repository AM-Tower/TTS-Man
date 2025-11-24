​# TTS_Man
TTS Manager is used to Manage TTS voices in EspNet.

* ESPnet TTS Summary

* Input
- Provide text via `input.txt` (one utterance per line).
- Run with:
  - `synth_wav.sh --models <model> input.txt`
  - `python espnet2/bin/tts_inference.py --train_config config.yaml --model_file model.pth --text input.txt --output_wav out.wav`

* Model Options
- Tacotron2: natural prosody, slower inference.
- Transformer-TTS: parallel, faster.
- FastSpeech2: controllable pitch, energy, speed.
- VITS: end-to-end, expressive variation.
- GST/Style models: emotion and style control.

* Controls
- **Speed**: `--speed_control_alpha` (e.g., 0.8 slower, 1.2 faster).
- **Pitch**: `p_factor` (e.g., 1.2 higher pitch).
- **Energy**: `e_factor` (e.g., 0.8 softer, 1.2 stronger).
- **Noise/Variation**: `--noise_scale`, `--noise_scale_dur`.
- **Emotion/Style**: `style_emb` (requires GST-trained model).

* Output
- WAV files generated in output directory.
- Playback handled externally (e.g., `aplay`, `sox`, Python `soundfile`).

* Notes
- Extreme values may break alignment or sound unnatural.
- Emotion/style control depends on training setup.
- ESPnet generates audio but does not manage system playback.


Tabs:
* Main: Text box, file location and Controls and to manage EspNet voices.
* Voices: Manage voice settings.
* Terminal: Run EspNet Commands.
* Audio: Audio player to play EspNet audio files.
* Settings: Manage settings.


# Table of Contents

- [TTS_Man](https://github.com/AM-Tower/TssMan#TssMan)
  - [Status](https://github.com/AM-Tower/TssMan#status)
  - [Goals](https://github.com/AM-Tower/TssMan#goals)
  - [How-to-use](https://github.com/AM-Tower/TssMan#how-to-use)
  - [Build](https://github.com/AM-Tower/TssMan#build)
  - [TTS_Man-Project-Structure](https://github.com/AM-Tower/TssMan#TssMan-project-structure)
  - [AI-Instructions](https://github.com/AM-Tower/TssMan#ai-instructions)
  - [Plan](https://github.com/AM-Tower/TssMan#plan)
  - [End-of-README](https://github.com/AM-Tower/TssMan#end-of-readme)

## Status
* In work.

## Goals
Write app to run EspNet Voice.

## How-to-use

Windows Translations update:
```
lupdate.exe ./src -ts translations/TTS_Man_en.ts translations/TTS_Man_es.ts
lrelease.exe translations/TTS_Man_en.ts translations/TTS_Man_es.ts
```

## Build:
Windows:

Debug:
```
cmd /c '"C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat" && cmake -S . -G "Visual Studio 17 2022" -B build && cmake --build build --config Debug'
```
Release:
```
cmd /c '"C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat" && cmake -S . -G "Visual Studio 17 2022" -B build && cmake --build build --config Release'
```

## Windows

### Vulkan
I do not use Vulkan for this app,
but to remove to remove all warnings during compilation,
I installed it to silence the warning.
* [Vulkan](https://www.lunarg.com/)

* The version I used:
    * https://www.lunarg.com/vulkan-sdk-and-ecosystem-tools-siggraph-2023/
    * https://vulkan.lunarg.com/sdk/home#windows

### MinGW
If you use MinGW will get this:
* Warning: Cannot find any version of the dxcompiler.dll and dxil.dll.
Recommend using MSVC.


## TTS_Man-Project-Structure

```
/
├── 📂 icons
│   ├── 📄 app.svg
│   ├── 📄 open.svg
│   ├── 📄 save.svg
│   ├── 📄 compare.svg
│   ├── 📄 about.svg
│   └── 📄 help.svg
├── 📂 translations
│   ├── 📄 TTS_Man_en.ts
│   ├── 📄 TTS_Man_es.ts
│   ├── 📄 TTS_Man_en.qm   # generated
│   └── 📄 TTS_Man_es.qm   # generated
├── 📂 src
│   ├── 📄 main.cpp
│   ├── 📄 MainWindow.h
│   └── 📄 MainWindow.cpp
├── 📄 TTS_Man.qrc
└── 📄 CMakeLists.txt

```
## AI-Instructions
AI Instructions:
1. Always use C‑style braces (opening brace on a new line), 
and not JavaScript Style.
Example:
```
void myFunction()
{
    if (condition)
    {
        // code
    }
    else
    {
        // code
    }
}
```

2. Every .cpp and .h file and function must begin with a Doxygen‑style comment block.
Keep each line header with * = 66 characters total to end of line.
* @version 0.6 [Increment] means to increment the number removing instruction [Increment]
same with: 
* @date 2025-11-07 [Todays date], remove [Todays date].
Ensure you are using todays date.
Ensure [AI] gets removed, it is an instruction to ensure your AI Name is in the list, 
do not duplicate.
Like Copilot, ChatGPT, Gemini, Grok, Claude, and so on.
Only alter this line to add yourself, and not add the line above, 
because this should show only the AI that worked on this code.
Ensure to use the correct comment statements depending on file type: cmake uses #
File Example:
```
/****************************************************************
 * @file MainWindow.cpp
 * @brief Implements the main application window.
 *
 * @author Jeffrey Scott Flesher with the help of AI: [AI]
 * @version 0.6 [Increment]
 * @date    2025-11-01 [Todays date]
 * @section License Unlicensed, MIT, or any.
 * @section DESCRIPTION
 * This file contains...
 ***************************************************************/
 ```
Function Example:
```
/****************************************************************
 * @brief Implements the main application window.
 * @param folderPath The absolute path of the directory to scan.
 * @param outputFilePath Absolute path of output file.
 * @return true if the file was successfully, false otherwise.
 ***************************************************************/
 ```
Class Example:
```
/****************************************************************
 * @class MainWindow
 * @brief Implements the main application window.
 ***************************************************************/
 ```
Inside of Class 
public:
signals:
private slots:
private:
all of them
Examples:
public:
```
/****************************************************************
 * @brief Sets command globally.
 * @param Gets version From Settings.
 ***************************************************************/
static void setCommand(const QString &versionFromSettings);
signals:
    /****************************************************************
    * @brief Emitted when output is available.
    * @param output The output text.
    * @param isError true if error output, false for standard output.
    ***************************************************************/
    void outputReceived(const QString &output, bool isError);
```

Define all private variables at bottom of file with comments.
If comments exist, and are adequate, you do not need to alter them.

4. Ensure you do not alter any code or comments you are not working on, 
unless it is to improve them. 
Ensure you do not drop functions, or functionality.
Show all code and function changes in full code, for a drop in replacement.
Show each file one at time, asking if I am ready for next.

5. Indent all functions inside a namespace, but do not add one unless needed,
I do not like to use namespaces unless required:
Example
```
namespace MyNameSpace
{
    void function()
    {
        ...
    }
}
```

6. Every file must end with a marker in this exact format below.
Keep each line header with * = 66 characters total to end of line, code can go over.
Try not to wrap code lines, but keep comments wrapped at 66 characters.
This comment tells me we are the end, I got the full file.
Replace MainWindow.cpp with the actual file name.
Example:
```
/************** End of MainWindow.cpp **************************/
```

7. If Bash make shellcheck compatible. Qt C++ Clazy warning free.
Use index based loops to avoid Clazy warning c++11 range-loop might detach Qt container.

8. Must work on Windows, Linux, and Mac.

9. Always refer to uploads of code, ensuring you do not remove functionality.
If you do not have uploaded code ask.


||||||||||||||||||||||||||||||||||||||||||||||||||||||
## Plan

# TTS_Man Qt App – Restart & Recovery Plan

## Project Overview

- **Goal:** Cross-platform Qt GUI for managing EspNet.AI TTS synthesis, voice profiles, and Python command execution.
- **Platforms:** Windows, Linux, Mac.
- **Tech Stack:** Qt Widgets (C++), Python 3.12 (via venv), EspNet.AI CLI integration.

---

## UI Structure & Features

### Main Tab
- **Text box:** Multi-line, one utterance per line.
- **Gender dropdown:** Male/Female selection.
- **File location field:** Browse and Save buttons.
- **Model selection:** Tacotron2, Transformer-TTS, FastSpeech2, VITS, GST/Style.
- **Controls:** Speed, Pitch, Energy, Noise, Emotion/Style.
- **Run TTS** and **Stop** buttons.
- **Output/status area:** Shows EspNet command and feedback.
- **Dynamic UI logic:**
  - Run TTS enabled only if text or file location is filled.
  - If file location is empty, text box is enabled; otherwise, disabled.
  - If text box is not empty, Browse button is disabled.
  - Save button enabled only if text box is not empty.
  - When Run TTS is pressed, switches to Terminal tab and runs the command.

### Voices Tab
- **Voice profile table:** ID, Name, Gender, Model, Speed, Pitch, Energy, Noise, Emotion.
- **Add, Edit, Delete** profile buttons.
- **Profiles renumbered after deletion.**

### Terminal Tab
- **Python terminal:** For EspNet commands.
- **Input area:** Python code/commands.
- **Run button:** Executes code in Python 3.12 venv.
- **Output area:** Displays stdout/stderr.
- **Startup:** Checks for venv and creates if missing.
- **Run TTS:** Command and parameters shown here.

### Audio Tab
- **Placeholder:** For future audio playback features.

### Help Tab
- **Placeholder:** For help/instructions.

### Settings Tab
- **Data folder field:** Browse and Save buttons.
- **EspNet installation folder field:** Browse button.
- **Settings saved to JSON file.**

---

## Coding Standards

- **C-style braces:** Opening brace on a new line.
- **Doxygen-style comment blocks:** For files, classes, and functions. Each line header is 66 characters.
- **Version and date:** Incremented with each major change.
- **AI author line:** Includes Copilot, ChatGPT, etc.
- **End-of-file marker:**  
  `/************** End of <filename> **************************/`
- **Private variables:** Defined at bottom of file with comments.
- **No dropped functions or functionality.**
- **Show all code changes in full for drop-in replacement.**
- **Show each file one at a time, ask if ready for next.**
- **Use namespaces only if needed.**
- **Shell scripts:** Shellcheck compatible.
- **Qt C++:** Clazy warning free, use index-based loops.
- **Cross-platform:** Must work on Windows, Linux, Mac.
- **Refer to uploaded code before making changes.**

---

## EspNet Command Construction

- **Parameters:** Model, Gender, Speed, Pitch, Energy, Noise, Emotion/Style, Input Text.
- **Example Command:**
  ```bash
  python3 espnet2/bin/tts_inference.py \
    --model_file exp/tts_train_tacotron2_raw_phn_tacotron2/model.pth \
    --train_config exp/tts_train_tacotron2_raw_phn_tacotron2/config.yaml \
    --text "Test" \
    --output_wav output.wav \
    --speed_control_alpha 1.0 \
    --p_factor 1.0 \
    --e_factor 1.0 \
    --noise_scale 0.0 \
    --gender male
  ```

## End-of-README
