# A Moment in Time

### Next Stop, Home.
*a little memory for the road.*

An interactive thermal-printing photobooth that captures fleeting moments and offers a little fortune for the journey ahead.

**Cornell Tech · Fall 2026 · Final Project**

<!-- Add a photograph of the completed photobooth here. -->

## Table of Contents

- [1. Project Plan](#1-project-plan)
- [2. Functioning Project](#2-functioning-project)
- [3. Design Process](#3-design-process)
- [4. Code and Design Archive](#4-code-and-design-archive)
- [5. Testing and Demonstration Video](#5-testing-and-demonstration-video)
- [Reflection](#reflection)

## 1. Project Plan

### Big Idea

At the end of a semester, we often find ourselves preparing to leave, saying goodbye to friends, and looking forward to whatever comes next. We wanted to create something that would allow people to pause and preserve a little piece of that moment.

A Moment in Time is a Raspberry Pi-powered photobooth that combines photography with a vintage railway-ticket aesthetic and fortune telling. Participants press a physical button, pose for three photographs, and receive a monochrome thermal ticket containing their photographs, a fortune, and a unique ticket number. The original color photographs are also stored digitally.

Rather than simply giving someone a photograph, we wanted to give them a little memory for the road.

### Original Concept: Orbit

Our original project was Orbit, an interactive desktop companion. We explored a voice-controlled task list, deadlines and priorities, a focus timer, animated facial expressions, celebratory movement, a camera, a Bluetooth lamp, and a button that users could press when the robot requested attention.

We prototyped the LCD, physical button and other individual components before reconsidering the direction. Orbit was designed for ongoing individual use, while the final showcase offered a chance to create an immediate, shared experience. The photobooth was a better fit for that context and allowed us to reuse the display, button, Raspberry Pi and other hardware. We also moved away from voice interaction, which would be less convenient in a noisy room.

### Timeline

| Period | Development milestone |
|---|---|
| Late November | Orbit concept, LCD experiments, component testing and Raspberry Pi setup |
| Dec 1–3 | Pivot to photobooth; explore visual identity, printer and enclosure |
| Dec 4–5 | BLE printing experiments, ticket design, camera workflow and physical interface |
| Dec 5–6 | Integrate ticket generation, face detection, sound, music and enclosure |
| Dec 6–7 | Integrated testing, exhibition operation and Bluetooth troubleshooting |
| Dec 7–8 | Retrieve photographs, organize digital copies and document the project |

### Parts Needed

| Component | Purpose |
|---|---|
| Raspberry Pi 5, microSD card and power supply | Main controller and local storage |
| USB webcam | Camera capture (requested 1280 × 720) |
| Nokia 5110 PCD8544 LCD | 84 × 48 monochrome interface |
| SparkFun Qwiic Button | Physical input and red LED feedback |
| HUIJUTCHEN mini thermal printer (MXW01) | Wireless physical ticket output |
| Thermal paper | Monochrome keepsakes |
| USB speaker (Jieli UACDemoV1.0) | Music, countdown and shutter |
| Jumper wires, breadboard and solder | Electrical prototyping and integration |
| Small house-shaped enclosure | Physical presentation and component housing |

### Fall-back Plan

| Failure or constraint | Response |
|---|---|
| API unavailable or internet disconnected | Select a local fortune instead |
| Printer fails, runs out of paper or loses power | Preserve original photographs and generated ticket; recover printing manually or distribute digital copies |
| No face detected | Return to idle after readiness timeout |
| Audio unsuitable for exhibition | Use silent mode |
| Campus network prevents ordinary SSH access | Use Tailscale when both devices are connected |
| Enclosure construction incomplete | Operate as a tabletop prototype |

The key reliability decision was to separate capturing photographs, generating the ticket, and printing. A printer failure should not destroy a participant's memories.

## 2. Functioning Project

### Final Experience

The device combines a small house-shaped enclosure, a camera, monochrome screen, illuminated button, speaker and thermal printer. The experience is designed to be self-guided after a single button press.

1. Animated stars and music invite the participant to press the button.
2. The welcome screen displays `MAKE A LITTLE WISH` and `2026 – 2027` for 2.5 seconds.
3. The camera preview appears and background music stops.
4. The participant has an initial two-second positioning period.
5. YuNet confirms face readiness for approximately two seconds.
6. A three-second countdown uses the screen, sound and flashing button LED.
7. A shutter sound and sparkle animation accompany photograph capture.
8. The participant has time to change poses; the capture sequence repeats until three photographs are saved.
9. The waiting animation, `THE STARS ARE WRITING BACK...`, appears while a fortune and ticket are generated.
10. Music resumes; when printing is enabled, the ticket is sent bottom-first to the printer.
11. The farewell screen concludes the session and the device returns to idle after successful completion.

<!-- Add actual interface photographs and a completed ticket here. -->

### System Architecture

```mermaid
flowchart TD
    B[Qwiic Button] --> P[Raspberry Pi 5]
    C[USB Webcam] --> P
    P --> F[OpenCV and YuNet]
    F --> P
    P --> L[Nokia 5110 LCD]
    P --> S[USB Speaker]
    P --> G[Pillow Ticket Generator]
    A[Optional Claude API] --> G
    H[Local Fortune Fallback] --> G
    P --> D[Original Color JPEGs]
    D --> G
    G --> T[Upright Ticket PNG]
    T --> R[Rotated Printing PNG]
    R --> U[FunPrint / BLE]
    U --> M[Thermal Printer]
```

### Interaction State Machine

```mermaid
flowchart TD
    I[Idle] -->|Button press| W[Welcome]
    W --> P[Position and Detect Face]
    P -->|Ready| C[Countdown]
    P -->|Timeout| I
    C --> F[Capture and Flash]
    F --> Q{Three photos captured?}
    Q -->|No| N[Next Pose]
    N --> C
    Q -->|Yes| G[Generate Fortune and Ticket]
    G --> T[Print or Preview]
    T -->|Success| E[Farewell]
    E --> I
    T -->|Failure| X[Error / Preserve Files]
```

This is a conceptual state diagram, not a literal listing of every state identifier. Long-running ticket generation and printing are separated from interface updates so the waiting animation can remain responsive.

## 3. Design Process

### 3.1 Visual Identity and Storytelling

We wanted the photobooth to feel warm, nostalgic and a little magical. We explored names including *Next Stop, Home*, *Next Stop, Tomorrow*, *Wish You Were Here*, *Until Next Time*, and *Before Tomorrow*. We chose *A Moment in Time* because it expresses the purpose of preserving memories without limiting the experience to a particular destination or holiday. *Next Stop, Home* remained part of the project's identity, while the phrase *a little memory for the road* reinforced the journey theme.

### 3.2 Printer and Ticket Design

We selected a compact thermal printer rather than an ink-based photo printer because of its size, inexpensive paper and custom-length monochrome output. The lack of color became part of the vintage aesthetic rather than something we tried to hide.

The ticket combines a railway ticket, traditional photo strip, postcard and fortune card. We tried several layouts before settling on three stacked landscape photographs. Landscape framing accommodates groups, while three photographs encourage participants to change poses without consuming excessive paper.

| Iteration | Decision and reasoning |
|---|---|
| QR code and barcode | Removed because they did not serve a necessary function and added clutter |
| Photo proportions and spacing | Adjusted to preserve group photographs and the preferred vertical arrangement |
| Decorative stars | Resized to fit within the printable area; simplified ornaments that resembled plus signs |
| Subtitle | Retained lowercase text for a softer, more personal appearance |
| Fortune section | Added a dedicated space with slightly angled text |
| Train and houses | Used to evoke the journey home and the winter season |
| Ticket length | Reduced excess space to conserve paper |
| Typography | Retained the preferred vintage serif and italic styling rather than replacing the original design |
| Ticket number | Added to identify individual sessions and support digital retrieval |

<!-- Add actual rejected ticket designs and final ticket design here. -->

### 3.3 Ticket Composition and Printing Orientation

We used a predesigned template (`ticket_frame.png`) rather than drawing the entire layout procedurally. Pillow places photographs and text into the template, preserving the visual identity while allowing dynamic content.

| Layout parameter | Value |
|---|---:|
| Ticket size | 384 × 1185 px |
| Photo size | 336 × 189 px |
| Photo X offset | 24 px |
| First photo Y offset | 200 px |
| Vertical gap | 7 px |
| Number of photos | 3 |

The later generator code shared during development used a fortune rotation angle of 1.7 degrees. The exact deployed generator should be treated as the authority for these layout constants.

We wanted the ticket to emerge bottom-first. Instead of changing the digital design, we rotate a separate print image by 180 degrees. `fortune_ticket.png` remains upright, while `fortune_ticket_print.png` is printer-oriented.

### 3.4 LCD and Button

The Nokia 5110 was originally used for Orbit's facial expressions. We first tested it with an Arduino, then moved to Raspberry Pi SPI control. The 84 × 48 resolution made displaying text and live photographs challenging, but suited the nostalgic aesthetic.

After soldering, the backlight worked while the image was blank. We isolated the display from the main application and tested full-screen pixel patterns. A bias of 4 and contrast of 40 worked in the isolated test; we explored higher contrast afterward. We also corrected the LCD orientation after it was mounted upside down, without rotating the saved photographs.

We tried animated instruction text, but changing dots and text size made the landing screen visually unstable. The final direction uses static `PRESS TO BEGIN` text with animated stars. The Qwiic button is steadily illuminated in idle, turns off during preparation, and flashes during the countdown. We chose physical input over voice or touch for a simple, recognizable interaction.

### 3.5 Camera and Face Readiness

The first implementation used fixed timing. We realized that participants might not be ready before the countdown, so we introduced face detection instead of simply extending every waiting period.

We investigated OpenCV's available detection interfaces and used YuNet through `FaceDetectorYN`. The local ONNX model avoids dependence on network access. The readiness logic uses a confidence threshold of 0.75, a two-second hold, approximately 0.5 seconds of tolerated temporary face loss, and a 0.15-second check interval. The first-pose waiting timeout is 45 seconds.

We require face readiness only before the first photograph. Applying it to every photograph could prevent participants from turning away or making playful poses. The remaining captures use a timed two-second posing break and three-second countdown.

The camera preview and saved photo are processed separately. The screen receives a resized monochrome preview with countdown and photo-number overlays; the original color JPEG does not contain those overlays. Face detection is used for presence/readiness, not facial recognition or identification.

### 3.6 Fortune Generation

We explored AI-generated text to give participants varied, short and encouraging fortunes. The intended messages are warm rather than predictive or overly specific. No participant photographs are needed for text generation.

The Anthropic API is optional. During testing we encountered missing credentials and runtime exceptions, including `ValueError` and `TypeError`. We kept a local fortune collection so a failed API request would not interrupt the experience. Examples observed during testing include *Good things take detours* and *Leave room for lovely surprises*.

### 3.7 Sound Design

We initially used synthesized countdown and shutter sounds. The synthesized shutter did not feel sufficiently recognizable, so we replaced it with a camera shutter recording from the freedesktop sound theme, processed with FFmpeg to increase perceived loudness and limit clipping. The countdown uses consistent sounds, followed by a more pronounced shutter cue.

For the background music, we discussed the fuller, playful quality of *Little Fortune Teller* and the warmer mood of *Last Train Home*. We wanted both qualities without distracting bells or sharp percussion. The selected original track was **A Warm Winter Waltz (Refined)**, saved as `waiting_music.wav`. Earlier music is preserved in `waiting_music_original.wav`.

Initially, music could continue throughout the experience. We decided to stop it when the camera preview begins, allowing the countdown and shutter to stand out. It resumes during the waiting and concluding stages. The application also has a silent mode for noise-sensitive environments.

### 3.8 Physical Enclosure and Wiring

We explored a railway ticket kiosk, a vintage movie camera, a travel bag and a small house. We chose the house because it connects to home, warmth and the holiday season. We considered thin wood and custom construction before working with a purchased house-shaped structure with its bottom removed.

The enclosure had to accommodate the camera's field of view, the button, the uneven LCD bezel, the Pi behind the front interface, a speaker and an unobstructed paper exit. We explored an internal removable mounting box so paper could be replaced without dismantling the entire exterior. The final mounting details should be recorded using photographs of the actual build.

We began with breadboard and jumper-wire connections, then explored soldering to reduce loose connections. Shared 3.3 V and ground connections were consolidated where appropriate. We kept the 3.3 V and 5 V supplies separate and tested individual components after wiring changes.

<!-- Add enclosure sketches, construction photographs and final internal wiring here. -->

### 3.9 Bluetooth Printer Experiments

We initially experimented with Purrint and Bleak. The printer was discoverable as MXW01, but connection attempts produced device-not-found errors, cancelled asynchronous operations and timeouts. We moved to FunPrint because its command-line image printing interface separated printer communication from the photobooth application.

A BLE-only controller configuration helped during development, after earlier Classic Bluetooth page timeouts. However, Bluetooth settings sometimes reverted to dual-mode, and connection failures persisted even after restoring BLE-only operation.

During exhibition troubleshooting, the printer appeared with RSSI values near −20 dBm, indicating a strong received signal. A direct Bleak connection still timed out after 30 seconds, and BlueZ sometimes removed the device entry during attempted connection. This isolated the immediate failure to Bluetooth connection establishment or discovery rather than ticket image generation. We considered stale device state, another connected client, wireless interference and controller settings, but did not conclusively establish the root cause.

We tested power cycling, rediscovery, clearing cached device entries, restarting Bluetooth and direct printing outside the application. We discussed a preflight connection script and persistent BLE-only configuration, but these are not claimed as deployed solutions.

### 3.10 Reliability, Remote Access and Privacy

We save each photograph before generating or printing the ticket. We do not automatically retry a failed physical print because an ambiguous failure could result in duplicate tickets. Instead, a saved print image can be recovered manually.

We initially accessed the Pi through campus Wi-Fi and local hostnames. Moving between networks complicated SSH access, so we installed Tailscale for remote development, debugging and photograph retrieval.

After the exhibition, we transferred session folders to a Mac using `rsync`. Ticket numbers help identify corresponding digital photographs. We considered a shared Google Drive folder, but raised concerns about exposing other participants' photographs. Private distribution based on ticket numbers was proposed instead. Participant images should not be committed to a public repository without permission.

## 4. Code and Design Archive

### Repository Structure

The following files are present in the repository at the time of documentation. Earlier implementations remain alongside the final application to preserve the development process.

```text
A-Moment-in-Time/
├── funprint/
├── models/
├── .gitignore
├── README.md
├── background_music.py
├── camera_preview.py
├── camera_shutter.wav
├── face_detection_test.py
├── face_detector.py
├── fortune_booth.py
├── fortune_booth_auto.py
├── fortune_booth_face_detection.py
├── fortune_booth_music.py
├── fortune_booth_real_shutter.py
├── fortune_booth_shutter.py
├── fortune_booth_sound.py
├── generate_music.py
├── photobooth_test.py
├── requirements-pi.txt
├── requirements-printer.txt
├── ticket_frame.png
├── ticket_generator.py
├── ticket_generator_ai.py
├── waiting_music.wav
└── waiting_music_original.wav
```

### Code Guide

| File | Purpose |
|---|---|
| [fortune_booth_music.py](fortune_booth_music.py) | Final integrated application and entry point |
| [fortune_booth.py](fortune_booth.py) | Early camera-based interaction |
| [fortune_booth_auto.py](fortune_booth_auto.py) | Automatic ticket generation and printing |
| [fortune_booth_sound.py](fortune_booth_sound.py) | Audio feedback iteration |
| [fortune_booth_shutter.py](fortune_booth_shutter.py) | Synthetic shutter iteration |
| [fortune_booth_real_shutter.py](fortune_booth_real_shutter.py) | Recorded shutter and print orientation iteration |
| [fortune_booth_face_detection.py](fortune_booth_face_detection.py) | Face readiness integration |
| [face_detector.py](face_detector.py) | YuNet detection and readiness logic |
| [background_music.py](background_music.py) | State-dependent background playback |
| [ticket_generator.py](ticket_generator.py) | Template-based composition |
| [ticket_generator_ai.py](ticket_generator_ai.py) | Fortune generation and local fallback |
| [camera_preview.py](camera_preview.py) | Camera preview testing |
| [face_detection_test.py](face_detection_test.py) | Independent face detection test |
| [photobooth_test.py](photobooth_test.py) | Early photobooth testing |
| [generate_music.py](generate_music.py) | Music generation experiments |
| [ticket_frame.png](ticket_frame.png) | Graphical ticket template |
| [models/](models/) | Local face detection assets |
| [funprint/](funprint/) | Printer software archive |
| [requirements-pi.txt](requirements-pi.txt) | Main environment dependency record |
| [requirements-printer.txt](requirements-printer.txt) | Printer environment dependency record |

### Hardware Wiring

#### Nokia 5110 (PCD8544)

| LCD signal | Raspberry Pi GPIO | Physical pin |
|---|---|---:|
| VCC | 3.3 V | 1 |
| GND | Ground | 6 |
| CLK | GPIO 11 / SCLK | 23 |
| DIN | GPIO 10 / MOSI | 19 |
| DC | GPIO 25 | 22 |
| CS | GPIO 22 | 15 |
| RST | GPIO 24 | 18 |

The LCD backlight connection should be verified against the physical build before recreating it. Power down the Pi before rewiring.

#### Qwiic Button

| Signal | Pi connection | Physical pin |
|---|---|---:|
| VCC | 3.3 V | 1 or 17 |
| GND | Common ground | Any ground pin |
| SDA | GPIO 2 | 3 |
| SCL | GPIO 3 | 5 |

I²C address: `0x6F`. The webcam and speaker connect over USB; the printer communicates over BLE.

### Raspberry Pi Setup

The development environment used Python 3.11, OpenCV 5.1.0, Pillow, NumPy, YuNet, the Adafruit PCD8544 library, Qwiic Button library, Anthropic API, FunPrint and ALSA.

Enable SPI and I²C through `sudo raspi-config` under Interface Options. Install system dependencies:

```bash
sudo apt update
sudo apt install -y git python3-venv python3-pip bluez i2c-tools \
  alsa-utils ffmpeg fonts-dejavu-core fonts-dejavu-extra
```

On a new Pi, clone the repository into the original project path (use an existing checkout if already present):

```bash
git clone https://github.com/kmkluaymaii/A-Moment-in-Time.git ~/orbit-display
cd ~/orbit-display
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-pi.txt
```

The requirements files are snapshots of the original environment. If an entry references a local path or a platform-specific package, adjust it for the target Pi rather than assuming the snapshot is portable. A clean installation has not been independently verified for this README.

The YuNet model used during development was stored at `models/face_detection_yunet.onnx`. See [OpenCV Zoo](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) for upstream model documentation and licensing.

### Printer Setup

FunPrint was installed in a separate environment, and the application expects the executable at `~/printer_test/.venv/bin/funprint`.

```bash
mkdir -p ~/printer_test
cd ~/printer_test
python3 -m venv .venv
source .venv/bin/activate
pip install git+https://github.com/eraldonio/funprint.git
```

See the archived `requirements-printer.txt` for the original environment. Upstream: [FunPrint](https://github.com/eraldonio/funprint).

Printer name: `MXW01`. Original printer address: `48:0F:57:55:02:83`. Change the configured address if using a different device.

The following temporary controller configuration was useful during development. It disables Classic Bluetooth accessories until restored:

```bash
sudo btmgmt power off
sudo btmgmt le on
sudo btmgmt bredr off
sudo btmgmt power on
sudo btmgmt info
bluetoothctl --timeout 15 scan le
```

Wait for discovery to finish before testing FunPrint. This configuration is not a guaranteed fix for the intermittent connection issue.

### Optional AI Configuration

Set the API key locally if using AI-generated fortunes:

```bash
export ANTHROPIC_API_KEY="YOUR_API_KEY"
```

Never commit a real key. A missing or unsuccessful API request should use the local fortune fallback.

### Run the Final Project

```bash
cd ~/orbit-display
source .venv/bin/activate

# Preview mode: no physical print
python fortune_booth_music.py

# Full experience
python fortune_booth_music.py --print

# Full experience without audio
python fortune_booth_music.py --print --silent
```

Preview mode allowed repeated testing without wasting paper and does not increment the ticket counter.

### Session Storage and Manual Recovery

```text
fortune_sessions/
└── YYYYMMDD_HHMMSS_microseconds/
    ├── photo_1.jpg
    ├── photo_2.jpg
    ├── photo_3.jpg
    ├── fortune_ticket.png
    └── fortune_ticket_print.png
```

The persistent counter is stored in `next_fortune_number.txt`. The number is reserved before the print attempt, so failures can leave gaps; chronological folder order is not necessarily identical to printed ticket numbering.

If printing fails, verify that no physical ticket was produced before manually retrying the saved printable image:

```bash
~/printer_test/.venv/bin/funprint --mac 48:0F:57:55:02:83 \
  image /path/to/fortune_ticket_print.png
```

### Troubleshooting

| Problem | Check |
|---|---|
| LCD blank | SPI wiring, common ground, reset, bias and contrast |
| LCD upside down | LCD rotation independent of camera rotation |
| Button unavailable | `i2cdetect -y 1` (look for `6f`) |
| Camera unavailable | USB connection and `/dev/video0` |
| Face detection fails | Model path, OpenCV support, lighting and timeout |
| Audio unavailable | `aplay -l`, speaker connection and output device |
| API error | Environment variable and local fallback |
| Printer missing | Power, paper, BLE scan and other connected clients |
| Printer connection timeout | `sudo btmgmt info`, direct Bleak test, Bluetooth logs and `sudo btmon` |
| SSH unavailable | Network connection and Tailscale status |

Useful logs:

```bash
sudo journalctl -u bluetooth -n 80 --no-pager
sudo btmon
```

### Transfer Photographs

Run from the local computer, not the Pi's SSH shell:

```bash
mkdir -p ~/Downloads/A-Moment-in-Time-Photos
rsync -avh --progress \
  pi@YOUR_PI_ADDRESS:~/orbit-display/fortune_sessions/ \
  ~/Downloads/A-Moment-in-Time-Photos/
```

Keep participant photographs and credentials out of the public repository. Verify that `.gitignore` excludes session folders, virtual environments, `.env` files, local logs and runtime ticket counters. Use consented demonstration photos only.

## 5. Testing and Demonstration Video

**Testing video:** <!-- TODO: insert the actual video link before submission. -->

### Component Testing

| Test | Observed result / status |
|---|---|
| LCD rendering | Isolated pixel-pattern test successful; display integrated |
| LCD orientation | 180-degree display rotation implemented |
| Physical button and LED | Integrated into start and countdown workflow |
| Camera capture | Color JPEGs saved successfully |
| Face detection | Independent test detected faces and reported readiness |
| Countdown and shutter | Integrated into capture sequence |
| Background music | Refined soundtrack selected and integrated |
| Ticket generation | Complete PNG tickets generated successfully |
| Local fortune fallback | Observed functioning during API errors |
| Persistent counter | Implemented; preview does not increment it |
| Printer communication | Individual printing worked during development; intermittent BLE failures remained |
| Error recovery | Failed print sessions retained photographs and printable PNG |
| Digital retrieval | Session folders transferred to local computer |

### Integrated Testing

The integrated workflow was tested from button input through photograph capture and ticket generation. Preview mode was used to refine the timing and interface without consuming paper. Direct printer tests and Bleak tests isolated connection failures independently of the main application.

The testing video should show the real enclosure, hardware, idle screen, button press, welcome animation, live preview, face readiness, countdown, three captures, waiting animation, generated ticket, and physical printing if successful footage is available. Show saved digital images or a failure-recovery example if printing is unavailable. Include only participant footage for which permission has been obtained.

### Known Limitations and Future Work

The primary unresolved issue was intermittent Bluetooth printer connectivity, despite strong advertising signals. The AI service also occasionally failed, but the local fallback preserved ticket generation. The monochrome LCD and printer limit preview and printed detail, while original color photographs retain their separate quality.

Future improvements include printer readiness checking, more reliable BLE reconnection, an explicit failed-print queue, clearer maintenance access, improved thermal image processing, private digital retrieval and automatic startup. These are proposed improvements, not features claimed to be completed.

## Reflection

A Moment in Time began as a completely different project, but the experimentation behind Orbit gave us a foundation to build something more suited to a shared experience. Throughout the project, we learned that interaction design is not just about whether a system works. The timing of a countdown, the sound of a shutter, the typography of a ticket and even the moment when music stops can change how someone feels about using a device.

The failures were equally important. Bluetooth debugging taught us to separate discovery, connection and application behavior. API failures taught us to keep the core experience independent of external services. Capturing and storing photographs before printing meant that a failed connection did not mean a lost memory.

Ultimately, the project brought together hardware, software, graphic design, sound and storytelling to create something people could take with them beyond the exhibition.

*A little memory for the road.*
