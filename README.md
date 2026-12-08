# A Moment in Time
Next Stop, Home.

## Final program
fortune_booth_music.py

## Run on Raspberry Pi
cd ~/orbit-display
source .venv/bin/activate

Preview without printing:
python fortune_booth_music.py

Full experience:
python fortune_booth_music.py --print

## Hardware
- Raspberry Pi 5
- USB webcam, /dev/video0
- Nokia 5110 PCD8544 LCD, 84x48
- LCD DC: GPIO 25
- LCD CS: GPIO 22
- LCD RESET: GPIO 24
- Qwiic Button: I2C address 0x6F
- USB speaker: Jieli UACDemoV1.0
- MXW01 Bluetooth thermal printer
- Printer MAC: 48:0F:57:55:02:83
- Ticket dimensions: 384 x 1185 pixels

## Software
- Python 3.11
- OpenCV 5.1.0
- YuNet neural network face detection
- Pillow
- NumPy
- Anthropic Claude API
- FunPrint
- ALSA / aplay

## Interaction
1. Animated landing screen with background music.
2. Press the red button.
3. Make a Little Wish animation: 2.5 seconds.
4. Camera preview appears and music stops.
5. Initial positioning: 2 seconds.
6. Face detection confirmation: 2 seconds.
7. Countdown: 3 seconds, with sound and LED.
8. Camera shutter and photo capture.
9. Repeat for three photographs.
10. AI fortune generation with local fallback.
11. Background music resumes.
12. Ticket prints bottom-first when printing is enabled.
13. Farewell and return to landing screen.

## Original soundtrack
A Warm Winter Waltz (Refined)
Stored as waiting_music.wav.

## Important configuration
- ANTHROPIC_API_KEY must be configured separately.
- Never commit API credentials to GitHub.
- FunPrint executable:
  ~/printer_test/.venv/bin/funprint

## Bluetooth printer setup
The printer required BLE enabled and BR/EDR disabled.

sudo btmgmt power off
sudo btmgmt le on
sudo btmgmt bredr off
sudo btmgmt power on

## System packages used
sudo apt install -y fonts-dejavu-extra ffmpeg alsa-utils

## Printing
Original upright image: fortune_ticket.png
Rotated printing image: fortune_ticket_print.png
Ticket counter: next_fortune_number.txt

Preview mode does not increment the counter.

