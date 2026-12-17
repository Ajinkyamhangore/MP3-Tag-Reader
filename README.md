<div align="center">

# MP3 Tag Reader & Editor

**Read and edit MP3 metadata from the Linux terminal using C.**

![C](https://img.shields.io/badge/Language-C-24568C?style=flat-square)
![GCC](https://img.shields.io/badge/Compiler-GCC-395570?style=flat-square)
![Linux](https://img.shields.io/badge/Platform-Linux%20%2F%20WSL-087E75?style=flat-square)
![ID3](https://img.shields.io/badge/Metadata-ID3v1%20%2B%20ID3v2-724BD0?style=flat-square)

[Quick start](#quick-start) · [Commands](#commands) · [How it works](#how-it-works) · [Verification](#verification) · [Format support](#format-support)

</div>

What happens when a new song title needs more space than the old one? Writing over the original bytes could damage the next field. This project parses the ID3 frames directly, recalculates their sizes and writes the updated MP3 to a temporary file before replacing the original.

### One edit, measured

The following comparison comes from editing a copy of the [included demo track](Man_Udhan_Varyache_Song.mp3). The new title is three bytes shorter. The audio stream produced the **same SHA-256 hash** before and after both edits.

```diff
- Title      : Man Udhan Varyache
+ Title      : Kolhapur Nights
- Artist     : Demo Ensemble
+ Artist     : Ajinkya Mhangore
  Album      : C Programming Lab
  Picture    : image/png | type 3 | 1053 bytes | embedded
```

## Quick start

Use Ubuntu or a VS Code terminal connected to Ubuntu through WSL. Download and extract the repository, then open the folder containing [Main.c](Main.c).

If GCC or Make is missing, install the build tools once with `sudo apt update && sudo apt install build-essential`.

```bash
gcc *.c
./a.out
```

You can also run `make` to build `a.out` and `make clean` to remove it.

With no arguments, the program opens `Man_Udhan_Varyache_Song.mp3`, a short original practice melody with an embedded waveform image. The reader uses standard C file operations and the system's `iconv` for text conversion. No dedicated tag library is required.

<details>
<summary><strong>See the actual terminal output</strong></summary>

```text
MP3 TAG READER
File       : Man_Udhan_Varyache_Song.mp3
Version    : ID3v2.3.0
Title      : Man Udhan Varyache
Artist     : Demo Ensemble
Album      : C Programming Lab
Year       : 2026
Genre      : Instrumental
Track      : 1/1
Comment    : Original practice melody
Picture    : image/png | type 3 | 1053 bytes | embedded
```

</details>

### Reproduce the edit

> [!IMPORTANT]
> Successful edits replace the selected file. Use a fresh copy for the demo and keep a backup of any personal recordings.

```bash
cp Man_Udhan_Varyache_Song.mp3 practice.mp3
./a.out -e -t "Kolhapur Nights" practice.mp3
./a.out -e -a "Ajinkya Mhangore" practice.mp3
./a.out -v practice.mp3
```

Run `./a.out` again to confirm the original sample still displays **Man Udhan Varyache**.

## Commands

| Action | Command |
|---|---|
| Show help | `./a.out -h` or `./a.out --help` |
| Print program version | `./a.out --version` or `./a.out -v` |
| Read a file | `./a.out -v practice.mp3` or `./a.out practice.mp3` |
| Change one field | `./a.out -e OPTION "VALUE" practice.mp3` |

The editor also accepts the shorter form `./a.out -t "New Title" practice.mp3`. Options are case-sensitive. Quote values and filenames containing spaces.

| Field | Option | ID3v2.3 frame | Example |
|---|---|---|---|
| Title | `-t` | `TIT2` | `./a.out -e -t "Morning Ride" practice.mp3` |
| Artist | `-a` | `TPE1` | `./a.out -e -a "Demo Ensemble" practice.mp3` |
| Album | `-A` or `-b` | `TALB` | `./a.out -e -A "Road Trips" practice.mp3` |
| Year | `-y` | `TYER` | `./a.out -e -y 2026 practice.mp3` |
| Genre | `-g` | `TCON` | `./a.out -e -g "Instrumental" practice.mp3` |
| Comment | `-c` or `-m` | `COMM` | `./a.out -e -c "Recorded in Pune" practice.mp3` |
| Track | `-T` | `TRCK` | `./a.out -e -T "2/10" practice.mp3` |

## How it works

```mermaid
flowchart TD
    A["Main.c reads the arguments"] --> B["Check the tag and audio headers"]
    B --> C{"Requested action"}
    C -->|View| D["Decode and display fields"]
    C -->|Edit| E["Validate the value and rebuild the tag"]
    E --> F["Copy audio to a temporary file"]
    F --> G{"Write and close succeeded?"}
    G -->|Yes| H["Rename the temporary file"]
    G -->|No| I["Discard it and report the error"]
```

### The byte-level detail that matters

ID3v2.3 uses **two different rules** for decoding a four-byte size. The same four bytes can represent different numbers.

| Bytes in hexadecimal | Where they appear | Calculation | Result |
|---|---|---|---|
| `00 00 02 01` | Tag header, 7 bits per byte | 2 × 128 + 1 | 257 bytes |
| `00 00 02 01` | Frame header, 8 bits per byte | 2 × 256 + 1 | 513 bytes |

The `number()` function takes the bit width as an argument. The reader checks the decoded length against the bytes remaining before it advances to the next frame. This keeps a bad length from sending the reader into the audio.

### Source map

| File | Where to look |
|---|---|
| [Makefile](Makefile) | Build with `make` and remove the executable with `make clean` |
| [Main.c](Main.c) | Argument handling, help and dispatch |
| [view.h](view.h) | Shared `Tag` and `Frame` structures |
| [view.c](view.c) | `load_tag()`, `next_frame()`, text decoding and picture details |
| [edit.h](edit.h) | Public interface for `edit()` |
| [edit.c](edit.c) | Input validation, frame construction, block copying and file replacement |

The editor copies audio in **8 KiB blocks**. Memory use grows mainly with the tag size, while editing time grows with the total file size.

## Verification

### Check the audio independently

After the two edits in [Quick start](#quick-start), run this optional check with FFmpeg installed. It hashes the first audio stream in each file without re-encoding it. A whole-file hash would also include the changed metadata.

```bash
for f in Man_Udhan_Varyache_Song.mp3 practice.mp3; do
    ffmpeg -v error -i "$f" -map 0:a:0 -c copy -f hash -hash sha256 -
done
```

Both runs on the demo produced this result.

```text
SHA256=f401f29ea64a6d4747a6b5e6f92617770e47194e7f8ada32e1f5f6e4ee4d1cbe
```

### Check a rejected edit

```bash
sha256sum practice.mp3
./a.out -e -y 20 practice.mp3
sha256sum practice.mp3
```

Expect `Invalid Year value.` and two identical file hashes. This time the entire file should stay unchanged.

<details>
<summary><strong>More checks to try</strong></summary>

| Test | Expected result |
|---|---|
| `gcc -Wall -Wextra -Werror -pedantic *.c` | Clean build on the tested Linux environment |
| `./a.out -e -t "पुणे" practice.mp3` followed by `./a.out practice.mp3` | Title displays in a UTF-8 terminal with a suitable font |
| `./a.out -e -T 4/2 practice.mp3` | Rejects a track number greater than the total |
| `./a.out -v missing.mp3` | Reports an error if the file does not exist |

</details>

## Format support

| Format | Supported behavior |
|---|---|
| ID3v1 and v1.1 | Reads fixed fields at the end of the file. Edits use short ASCII values, numeric genre IDs and a single track number. |
| ID3v2.2 | Handles common three-character frame IDs and six-byte frame headers. |
| ID3v2.3 | Reads and edits common text fields and comments. Reports embedded picture information. |
| ID3v2.4 | Handles common frames with synchsafe sizes and uses `TDRC` for the year. |
| Both v1 and v2 | Displays both tags. Edits target v2 only. |

**Scope and limits**

- The file must already have a supported tag. The program checks for a plausible MPEG Layer III header and does not decode the full recording.
- ID3v2 tag bodies are limited to 32 MiB. Tag-wide unsynchronisation is unsupported. Supported extended headers are read-only.
- The editor changes the first matching v2 frame or adds a missing field. A replacement comment uses the English language code and an empty description.
- Cover artwork is read-only. Some special or binary frames display a status or byte count.

---

**[Ajinkya Ananda Mhangore](https://github.com/Ajinkyamhangore)** · C programming · Binary file handling · Embedded systems
