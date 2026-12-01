# AI Desk Robot

A Raspberry Pi Zero 2 W desk companion with an animated 480 × 320 face, push-to-talk voice, Grok responses, and an optional Spotify display. The project combines Python, Linux audio, API integration, and custom SolidWorks enclosure parts.

## Project status

The prototype is running on the Raspberry Pi. Its voice loop records from a USB microphone, sends the clip to xAI speech-to-text, sends the transcript to Grok, then plays an xAI text-to-speech response through a USB speaker. The face shows listening, thinking, speaking, and other expressions during the interaction.

The laptop simulator runs the display without Pi hardware. The enclosure is still a CAD prototype. Remaining hardware work includes validating the physical GPIO button, improving reliable fullscreen startup, tuning audio levels, and completing Spotify authorization and end-to-end checks.

## What it does

- Draws animated idle, listening, thinking, speaking, happy, sleeping, and error expressions.
- Uses a threaded voice pipeline so API and audio work do not block the display animation.
- Uses Grok to choose a response and a face or music view.
- Supports USB audio on the Pi, a keyboard fallback, and an optional GPIO 17 push-to-talk button.
- Includes a demo music screen and an optional Spotify Connect control and metadata adapter.
- Includes a Windows/Linux laptop simulator and SolidWorks head-shell and cover parts.

### Voice controls

- **Keyboard:** tap **V** once to start recording, speak, then tap **V** again to send the recording. **P** works as an alias. Do not hold the key.
- **GPIO button:** press and hold the wired button while speaking, then release it to send.

## Voice pipeline

```mermaid
flowchart LR
    Mic[USB microphone] --> STT[xAI speech-to-text]
    STT --> Chat[Grok chat response]
    Chat --> Face[Robot expression or music view]
    Chat --> TTS[xAI text-to-speech]
    TTS --> Speaker[USB speaker]
```

The same `XAI_API_KEY` is used for the xAI speech-to-text, Grok chat, and text-to-speech requests. Chat memory is per recording: the app does not currently save conversation history between turns or restarts. If cloud speech output fails, `espeak-ng` is used as a local fallback.

## Run the simulator

Python 3.10 or later with Tkinter is required. The application uses the Python standard library; no pip packages are required.

```bash
python3 run_simulator.py
python3 run_simulator.py --demo
```

On Windows, double-click **Start Robot Simulator.cmd**, or run:

```powershell
py -3 run_simulator.py
```

The simulator can render the face without an API key or microphone. A real voice turn also needs a microphone and an `XAI_API_KEY` in `.env`.

## Install or update on Raspberry Pi OS

For a new checkout:

```bash
git clone https://github.com/oqablawi/ai-desk-robot.git
cd ai-desk-robot
cp .env.example .env
nano .env
bash scripts/install_pi.sh
sudo reboot
```

Set `XAI_API_KEY` in `.env` before testing voice. The install script installs the system packages, creates the virtual environment, and adds a desktop autostart entry. It does not configure the Wi-Fi network or create the xAI key.

To update an existing checkout:

```bash
cd ~/ai-desk-robot-latest  # use the actual folder you cloned into
git pull --ff-only origin main
bash scripts/install_pi.sh
sudo reboot
```

The Pi display starts from the desktop session. Fullscreen behavior can depend on the Pi's window manager and display configuration; `ROBOT_FULLSCREEN=1` requests fullscreen from the app.

### Audio setup notes

Connect the USB microphone and speaker, then use `arecord -l` and `aplay -l` to see the device names detected by Raspberry Pi OS. Device names and card numbers can change when USB devices are reconnected. `ROBOT_AUDIO_INPUT` and `ROBOT_AUDIO_OUTPUT` in `.env` can override the defaults if your devices use different ALSA names. A powered USB hub may be needed if the Pi cannot reliably power both audio devices.

For the physical push-to-talk button, wire a momentary switch between **BCM GPIO 17** (physical pin 11) and ground. The software enables the internal pull-up. Change `ROBOT_PTT_PIN` in `.env` if you use another GPIO.

## Spotify (optional)

The repository includes Spotify authorization and playback controls. To use them, create a Spotify developer app, set the redirect URI to `http://127.0.0.1:8765/callback`, and set `SPOTIFY_CLIENT_ID` in `.env`. Run the one-time login from the Pi desktop, then set `ROBOT_MODE=spotify` and restart. The robot controls an existing Spotify Connect device; it does not stream or rebroadcast audio itself. Spotify authorization and playback need to be validated with your account and a Connect device.

## Development

Set `PYTHONPATH` to `src` and run the existing unit suite:

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

PowerShell:

```powershell
$env:PYTHONPATH = "src"
py -3 -m unittest discover -s tests -v
```

The GitHub Actions workflow runs this suite for pushes and pull requests. Tk rendering checks may skip when a graphical display is unavailable.

## Repository map

- `src/robot_display/` — display, voice, Grok, configuration, and Spotify modules
- `tests/` — unit tests for AI parsing, configuration, display behavior, robot states, Spotify, and voice
- `docs/architecture.md` — module boundaries and system flow
- `docs/hardware.md` — parts and GPIO wiring plan
- `DEVELOPMENT.md` — simulator, test, and Raspberry Pi workflow
- `ROADMAP.md` — current build status and next hardware steps
- `cad/` — SolidWorks head-shell and rear-cover prototype parts
- `scripts/install_pi.sh` — Raspberry Pi OS package, virtual environment, and autostart setup

## Security and project boundaries

Keep API keys and Spotify tokens in local files. `.env` and `.spotify-token.json` are ignored by Git; never commit real credentials, private recordings, or local configuration. The CAD files and software are prototypes; measure the physical parts before printing or assembling the enclosure.
