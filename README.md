<div align="center">

<img src="assets/hero.svg" alt="MP3 Tag Reader and Editor 3D Hero Banner" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=00F0FF&center=true&vCenter=true&width=720&lines=Read+%26+Edit+ID3v1+and+ID3v2+Tags+in+Pure+C;Synchsafe+Bitwise+Decoding+%E2%80%A2+Zero+Audio+Corruption;Built+with+Binary+File+I%2FO+%26+Modular+Architecture" alt="Typing SVG" />
</a>

<br/>

![Language](https://img.shields.io/badge/Language-C-00F0FF?style=for-the-badge&logo=c&logoColor=0D1117)
![Compiler](https://img.shields.io/badge/Compiler-GCC-8B5CF6?style=for-the-badge&logo=gnu&logoColor=white)
![ID3](https://img.shields.io/badge/ID3-v1%20%7C%20v2.3%20%7C%20v2.4-FF2E93?style=for-the-badge)
![Repo Stars](https://img.shields.io/github/stars/Sahilhamids/MP3-Tag-Reader-Editor?style=for-the-badge&color=00F0FF&logo=github)

</div>

<br/>

A lightweight, high-precision **command-line MP3 metadata engine** written in **C** to inspect and edit **ID3v1 / ID3v1.1** and **ID3v2.3 / ID3v2.4** tags in-place. Developed as part of Advanced C Programming coursework, it combines low-level binary file I/O (`rb` / `r+b`), bitwise synchsafe integer decoding, and dynamic memory management without corrupting underlying audio frames.

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## ✨ Features

<div align="center">
  <img src="assets/features.svg" alt="Animated 3D Feature Cards" width="100%"/>
</div>

- **Auto-Detect Engine**: Automatically detects `ID3v2.3`, `ID3v2.4`, `ID3v1`, and `ID3v1.1` tags, prioritizing modern ID3v2 headers with seamless ID3v1 fallback.
- **In-Place Tag Editor**: Modifies Title (`-t`), Artist (`-a`), Album (`-A`), Year (`-y`), Track (`-T`), Comment (`-C`), and Genre (`-g`) directly in binary `r+b` mode.
- **Synchsafe Bitwise Parser**: Decodes 4-byte 7-bit synchsafe integers (`0x7F` MSB-masked) and big-endian 32-bit frame lengths with clean memory deallocation.

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 🎬 Live Demo

<div align="center">
  <img src="assets/demo.svg" alt="Animated Terminal Demo" width="100%"/>
</div>

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 🏗️ Architecture

```mermaid
flowchart LR
    CLI["main.c<br/>CLI Dispatcher"] -->|"View (-v / file.mp3)"| Reader["reader.c<br/>Tag Orchestrator"]
    CLI -->|"Modify (-t -a -A -y -T -C -g)"| Modify["modify.c<br/>In-Place Writer"]
    Reader -->|"Header = ID3"| V2["id3v2.c<br/>Synchsafe & Frame Parser"]
    Reader -->|"Fallback: SEEK_END - 128"| V1["id3v1.c<br/>128-Byte Epilogue Parser"]
    V2 --> View["view.c<br/>Formatted Output & free()"]
    V1 --> View
    Modify -->|"r+b Binary Stream"| MP3[("MP3 Audio File")]
```

<details>
<summary><b>Supported ID3v2 Frame Mappings</b></summary>

| Flag | Frame ID | Description |
| :--- | :--- | :--- |
| `-t` | `TIT2` | Song Title |
| `-a` | `TPE1` | Artist |
| `-A` | `TALB` | Album |
| `-y` | `TYER` / `TDRC` | Year / Recording Time |
| `-T` | `TRCK` | Track Number |
| `-g` | `TCON` | Content / Genre |
| `-C` | `COMM` | Comment |

</details>

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 🧰 Tech Stack

<div align="center">
  <img src="assets/tech-stack.svg" alt="Tech Stack" width="100%"/>
</div>

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 🚀 Quick Start

### 1. Compile
```bash
gcc -Wall -Wextra -o mp3reader main.c reader.c id3v1.c id3v2.c view.c modify.c
```
*(On Windows, use `-o mp3reader.exe`)*

### 2. View Tags
```bash
./mp3reader sample.mp3
# or
./mp3reader -v sample.mp3
```

### 3. Modify Tags
```bash
./mp3reader -t "New Song Title" sample.mp3
./mp3reader -a "Artist Name" sample.mp3
./mp3reader -A "Album Name" sample.mp3
./mp3reader -y "2024" sample.mp3
./mp3reader -T "3" sample.mp3
./mp3reader -C "My Favorite Song" sample.mp3
./mp3reader -g "Rock" sample.mp3
```

### 4. Help Menu
```bash
./mp3reader -h
```

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 📁 Project Structure

<details>
<summary><b>Click to expand repository tree</b></summary>

```text
MP3TagReader/
├── main.c              # Command-line interface and argument dispatcher
├── reader.c            # File validation and metadata parser orchestrator
├── id3v1.c             # ID3v1 / ID3v1.1 parser and genre table
├── id3v2.c             # ID3v2.3 / ID3v2.4 frame parser and synchsafe decoder
├── view.c              # Formatted terminal output and memory deallocation
├── modify.c            # In-place tag modification for both versions
├── include/
│   ├── mp3.h           # Core structs (tag_info) and common enums
│   ├── id3v1.h         # ID3v1 prototypes
│   ├── id3v2.h         # ID3v2 prototypes
│   ├── reader.h        # Reader prototypes
│   └── modify.h        # Tag modifier prototypes
├── assets/             # Animated 3D SVGs for README
├── sample.mp3          # Sample MP3 file for testing
└── NOTES.md            # Detailed technical documentation and spec notes
```

</details>

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 🗺️ Roadmap

- [x] Auto-detect ID3v2.3, ID3v2.4, ID3v1, and ID3v1.1 tags
- [x] In-place metadata modification for 7 core tag fields
- [ ] Add `Makefile` for one-command cross-platform builds
- [ ] Support adding/removing embedded album art (`APIC` frames)

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repository and open a pull request.

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00F0FF,50:8B5CF6,100:FF2E93&height=120&section=footer" width="100%" alt="Animated Footer Wave"/>
</div>
