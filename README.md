# VoxType + ydotool — Voice Typing on Ubuntu

Hold a key, speak, release — text appears at your cursor. Uses [VoxType](https://voxtype.io) for speech recognition on your own computer and [ydotool](https://github.com/ReimuNotMoe/ydotool) to type the result into any application.

## Prerequisites

- Ubuntu (tested on 24.04 and 26.04)
- A working microphone
- `curl` installed (`sudo apt install curl`)
- systemd user sessions enabled (default on Ubuntu desktop)

## Setup

### 1. Install ydotool

**Ubuntu 26.04 or later:** the packaged version is current and includes the udev rule and the user service:

```bash
sudo apt update
sudo apt install ydotool
systemctl --user enable ydotool
```

Then run only the `usermod` command from step 2 and skip step 3.

**Ubuntu 24.04:** the packaged version (0.1.8) is too old, so use the prebuilt binaries:

```bash
sudo curl -fL -o /usr/local/bin/ydotool \
  https://github.com/ReimuNotMoe/ydotool/releases/download/v1.0.4/ydotool-release-ubuntu-latest

sudo curl -fL -o /usr/local/bin/ydotoold \
  https://github.com/ReimuNotMoe/ydotool/releases/download/v1.0.4/ydotoold-release-ubuntu-latest

sudo chmod +x /usr/local/bin/ydotool /usr/local/bin/ydotoold
```

### 2. Configure uinput permissions

```bash
# Add yourself to the input group (hotkey and typing access) and render group (GPU access, see step 9)
sudo usermod -aG input,render $USER

# Create udev rule for uinput access
sudo tee /etc/udev/rules.d/80-uinput.rules << 'EOF'
KERNEL=="uinput", GROUP="input", MODE="0660"
EOF

# Reload udev rules
sudo udevadm control --reload-rules
sudo udevadm trigger /dev/uinput
```

> **Security note:** Members of the `input` group can read every keystroke, and so can any program they run. VoxType needs this for its hold-to-talk hotkey. To avoid it, see [Toggle mode without the `input` group](#toggle-mode-without-the-input-group).

### 3. Create ydotool user service

```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/ydotool.service << 'EOF'
[Unit]
Description=ydotool daemon (user)

[Service]
ExecStart=/usr/local/bin/ydotoold
Restart=always

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable ydotool
```

### 4. Install VoxType

Set `VERSION` to the latest release from https://github.com/peteonrails/voxtype/releases (this guide was last tested with 2.0.0: dictation on an Ubuntu 26.04 laptop, and the setup commands in clean 24.04 and 26.04 containers, which cannot test the hotkey, microphone or typing). The package is a ~30 MB download and uses ~70 MB on disk.

```bash
VERSION=2.0.0
curl -fL -o /tmp/voxtype_latest.deb \
  "https://github.com/peteonrails/voxtype/releases/download/v${VERSION}/voxtype_${VERSION}-1_amd64.deb"
sudo apt update
sudo apt install /tmp/voxtype_latest.deb
```

### 5. Download the speech model

```bash
voxtype setup --download --model parakeet-ultra-Q8_0.gguf
```

This is Parakeet Ultra (~740 MB). It was faster and more accurate than Whisper in our [comparison](#speech-models) and supports 25 European languages. For other languages, use [Whisper](#using-whisper-instead).

### 6. Configure VoxType

```bash
mkdir -p ~/.config/voxtype

cat > ~/.config/voxtype/config.toml << 'EOF'
state_file = "auto"
engine = "parakeet"

[hotkey]
# Key to hold for push-to-talk
# Common choices: SCROLLLOCK, PAUSE, RIGHTALT, F13-F24
# Use `evtest` to find key names for your keyboard
key = "RIGHTALT"
modifiers = []

[audio]
device = "default"
sample_rate = 16000
max_duration_secs = 60

[parakeet]
model = "parakeet-ultra-Q8_0.gguf"

[output]
mode = "type"
fallback_to_clipboard = true
type_delay_ms = 0

[output.notification]
on_recording_start = false
on_recording_stop = false
on_transcription = false
EOF
```

### 7. Create VoxType user service

```bash
cat > ~/.config/systemd/user/voxtype.service << 'EOF'
[Unit]
Description=VoxType voice typing
PartOf=graphical-session.target
Wants=ydotool.service
After=graphical-session.target ydotool.service

[Service]
ExecStart=/usr/bin/voxtype
Restart=always
RestartSec=3

[Install]
WantedBy=graphical-session.target
EOF

systemctl --user daemon-reload
systemctl --user enable voxtype
```

The service has to start with the graphical session, not with `default.target`. Otherwise VoxType can start before the display is available and then runs without access to it, which it needs for the clipboard fallback and the on-screen display.

### 8. Reboot and verify

```bash
sudo reboot
```

After reboot:

```bash
systemctl --user status ydotool
systemctl --user status voxtype
ydotool type "hello world"
voxtype setup check
```

Both services should show `active (running)`. The `ydotool type` command should type "hello world" at your cursor. `voxtype setup check` verifies groups, the output chain, the model and the daemon in one go and should end with `All checks passed!`.

The first start can take up to about 20 seconds before VoxType is ready, because it prepares the model for your GPU. Later starts take about a second.

### 9. Check GPU acceleration

VoxType uses the GPU automatically if it can. Check that it does:

```bash
voxtype info accel
# Should show: State: gpu, Backend: vulkan
```

Right after a start it can show `Not determinable` for a few seconds. If it still does not show `gpu` after that, see [GPU acceleration](#gpu-acceleration-vulkan).

## Usage

**Hold Right Alt** to record, **release** to transcribe. Text appears at your cursor position in any application.

**Recording indicator:** Since 1.4.1, VoxType no longer shows its on-screen display on GNOME, Ubuntu's default desktop. GNOME does not support Wayland layer-shell, and the ordinary window used before could take keyboard focus and swallow the first characters. To hear when recording starts and stops instead, add this to the config and restart VoxType:

```toml
[audio.feedback]
enabled = true
```

### Changing the hotkey

Edit `~/.config/voxtype/config.toml` and change the `key` value:

```toml
key = "SCROLLLOCK"   # or "PAUSE", "F13", etc.
```

Use `evtest` to find key names for your keyboard (`sudo apt install evtest`).

> **Note:** On many non-US layouts Right Alt is AltGr, which you need for characters like `@` and `€`. Pick a different key (e.g. `SCROLLLOCK` or `PAUSE`) if that applies to you.

### Toggle mode without the `input` group

GNOME can trigger VoxType itself, so VoxType does not have to read your keyboard. The trade-off is that you press once to start and once to stop instead of holding a key.

1. Set `enabled = false` under `[hotkey]` in `~/.config/voxtype/config.toml` and restart VoxType.
2. In **Settings > Keyboard > Keyboard Shortcuts > Custom Shortcuts**, add a shortcut that runs `voxtype record toggle`.
3. ydotool still needs `/dev/uinput`. Give it a dedicated group and leave `input`:

```bash
sudo groupadd -f uinput
echo 'KERNEL=="uinput", GROUP="uinput", MODE="0660", OPTIONS+="static_node=uinput"' \
  | sudo tee /etc/udev/rules.d/99-voxtype-uinput.rules
sudo usermod -aG uinput $USER
sudo gpasswd -d $USER input
sudo reboot
```

These steps follow the VoxType manual and have not been tested as part of this guide.

### Non-US keyboard layouts on GNOME (optional)

ydotool always types as if you had a US keyboard. With another layout active, some characters come out wrong, for example Y and Z on a German layout. VoxType also skips ydotool for text with characters like `ä` or `é` and uses the clipboard instead.

VoxType 1.4.2 and later can type through GNOME's remote desktop portal instead, which follows the active layout. Add this line to the existing `[output]` section of the config and restart VoxType. ydotool stays as a fallback:

```toml
driver_order = ["portal", "ydotool", "clipboard"]
```

GNOME asks for permission the first time you dictate. This option is new in this guide and only had a short test with VoxType 2.0.0 on Ubuntu 26.04.

> **Characters can get lost:** characters that are not on the active layout disappear without a warning. On the plain US layout, "Grüße" becomes "Gre". This is reported as [peteonrails/voxtype#1320](https://github.com/peteonrails/voxtype/issues/1320). To dictate English and German without switching, add the layout **English (intl., with AltGr dead keys)** in **Settings > Keyboard > Input Sources**. Its normal keys match the US layout and it also has `ä`, `ö`, `ü`, `ß` and `€`.

### Restarting services

```bash
systemctl --user restart voxtype
systemctl --user restart ydotool
```

## Performance Optimization

### GPU acceleration (Vulkan)

Since 2.0, VoxType is a single program that uses the GPU through Vulkan automatically and falls back to the CPU. The separate `voxtype setup gpu --enable` step from 1.x is no longer needed.

If `voxtype info accel` does not show `State: gpu`, install the Vulkan packages (normally already present on Ubuntu desktop), make sure you are in the `render` group (step 2), and restart VoxType:

```bash
sudo apt install mesa-vulkan-drivers libvulkan1
systemctl --user restart voxtype
```

**Whisper on Intel graphics:** a [fix for Intel GPUs](https://github.com/peteonrails/voxasr/issues/1) in 1.4.2 made Whisper slower there ([voxasr#2](https://github.com/peteonrails/voxasr/issues/2)). On an i7-1370P / Iris Xe, Whisper `small.en` is now faster on the CPU. If you use Whisper on an Intel GPU, add this to the config and restart VoxType:

```toml
[inference]
device = "cpu"
```

This setting applies to all models, so remove it if you switch to Parakeet, which is much faster on the GPU. Only the Iris Xe has been tested.

### Speech models

This guide uses Parakeet Ultra. On an i7-1370P / Iris Xe it clearly beat Whisper (timings from VoxType 2.0.0, word errors from 1.4.1):

| Model                      | Download | 4.8 s clip | 11 s clip | Word errors |
| -------------------------- | -------- | ---------- | --------- | ----------- |
| **Parakeet Ultra (Q8_0)**  | ~740 MB  | ~0.2s      | ~0.4s     | 3.4%        |
| Whisper `small.en`, CPU    | ~466 MB  | 1.6–5.0s   | 1.7–4.0s  | 7.3%        |
| Whisper `small.en`, GPU    | ~466 MB  | 3.5–7.0s   | 3.6–6.2s  | 7.3%        |
| Whisper `large-v3-turbo`   | ~1.6 GB  | —          | ~12s      | — (1.4.1; invented words, failed on one clip) |

The Whisper times vary a lot with how warm the laptop is. Word errors come from only 15 short clips of read English (LibriSpeech), so treat them as a rough guide. Parakeet Ultra detects the language automatically and supports 25 European languages, including English and German.

**Switching from Whisper:** if you set up VoxType with an earlier version of this guide, download Parakeet Ultra and make it the active model:

```bash
voxtype setup --download --model parakeet-ultra-Q8_0.gguf --activate
systemctl --user restart voxtype
```

Once it works, you can delete the Whisper models (`ggml-*.bin`) you no longer need from `~/.local/share/voxtype/models/`. For example, `small.en` takes up 466 MB:

```bash
rm ~/.local/share/voxtype/models/ggml-small.en.bin
```

**Remove the old workaround:** earlier versions of this guide recommended `runtime = "legacy"` for Parakeet or Whisper. VoxType 2.0 removed the old engine and ignores that line, so you can delete it from your config.

### Using Whisper instead

Whisper supports more languages than Parakeet Ultra. Download a model and make it the active one:

```bash
voxtype setup --download --model small.en --activate
systemctl --user restart voxtype
```

Size and accuracy of the most common models (general guidance; `small.en` is timed in the table above):

| Model          | Size    | Speed   | Accuracy               |
| -------------- | ------- | ------- | ---------------------- |
| tiny.en        | ~75 MB  | Fastest | Lower                  |
| base.en        | ~142 MB | Fast    | Good                   |
| **small.en**   | ~466 MB | Medium  | Better                 |
| medium.en      | ~1.5 GB | Slow    | High                   |
| large-v3-turbo | ~1.6 GB | Slow    | High (multilingual)    |
| large-v3       | ~3.1 GB | Slowest | Highest (multilingual) |

To use another model, run the same commands with its name from the table. The `.en` models only understand English. For other languages, use a multilingual model and set the language in the `[whisper]` section of the config, because the default is English:

```toml
language = "auto"   # or a language code such as "ja"
```

## Troubleshooting

| Problem                                  | Fix                                                                                                                                    |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `ydotool type` does nothing              | Check `systemctl --user status ydotool` — the daemon must be running                                                                   |
| Permission denied on `/dev/uinput`       | Verify you're in the `input` group: `groups $USER`. Log out and back in after `usermod`.                                               |
| VoxType not typing (but transcribing)    | ydotoold may not be running. Check with `systemctl --user status ydotool`                                                              |
| Wrong microphone                         | List sources with `pactl list sources short` (`sudo apt install pulseaudio-utils`) and set `device` in `config.toml` to the source name                                     |
| Transcription quality is poor            | If you use Whisper, try [Parakeet Ultra](#speech-models) or a [larger Whisper model](#using-whisper-instead) (slower) |
| `voxtype info accel` does not show `State: gpu` | See [GPU acceleration](#gpu-acceleration-vulkan). Your user may not be in the `render` group. Check with `groups $USER`. Fix: `sudo usermod -aG render $USER`, then log out and back in. |
| Hotkey stops working after re-plugging an external keyboard | VoxType did not pick the keyboard up again. Run `systemctl --user restart voxtype`. |
| No on-screen display | Expected on GNOME since 1.4.1, see [Usage](#usage). On other desktops, if the log shows `OSD frontend: none`, VoxType started before the graphical session. Use the unit from step 7, then run `systemctl --user daemon-reload && systemctl --user reenable voxtype` and `systemctl --user restart voxtype`. |
| Text appears slowly after transcription | Since 1.4.1, `type_delay_ms = 0` is raised to 10 on GNOME, which adds about 20 ms per character. Set `type_delay_ms = 1` to type faster (worked in a short test on Ubuntu 26.04), but see the next row. |
| Short dictations do not appear, log shows `(0 chars)` | Known problem with Parakeet on Intel GPUs in 1.4.0 and 1.4.1, [fixed in 1.4.2](https://github.com/peteonrails/voxasr/issues/1). [Update VoxType](#updating-voxtype). |
| Whisper is slow on an Intel GPU | Known slowdown since 1.4.2 ([voxasr#2](https://github.com/peteonrails/voxasr/issues/2)), see [GPU acceleration](#gpu-acceleration-vulkan). |
| Wrong characters (e.g. Y and Z swapped) or missing umlauts | The keyboard layout does not match the typing method, see [Non-US keyboard layouts](#non-us-keyboard-layouts-on-gnome-optional). |
| No space between two dictations | Add `append_text = " "` under `[output]` in the config and restart VoxType. |
| Everything after the first capital letter is in UPPERCASE | GNOME missed the release of Shift. Use 1.4.1 or later with `type_delay_ms = 0`, or set `type_delay_ms = 10`. |

## Updating VoxType

> **Privacy:** Versions before 1.3.0 write the text you dictate to the systemd journal. Upgrading stops this but does not remove existing entries. Journal entries cannot be deleted per service; `sudo journalctl --rotate && sudo journalctl --vacuum-time=1s` clears the archived logs of the **whole system**.

```bash
# Check current version
voxtype --version

# Set VERSION to the latest release from:
# https://github.com/peteonrails/voxtype/releases
VERSION=2.0.0
curl -fL -o /tmp/voxtype_latest.deb \
  "https://github.com/peteonrails/voxtype/releases/download/v${VERSION}/voxtype_${VERSION}-1_amd64.deb"

# Stop, upgrade, restart
systemctl --user stop voxtype
sudo apt update
sudo apt install /tmp/voxtype_latest.deb
systemctl --user start voxtype

# Verify (wait a few seconds for the model to load)
voxtype --version
systemctl --user status voxtype
voxtype info accel
```

Your config (`~/.config/voxtype/config.toml`) and downloaded models (`~/.local/share/voxtype/models/`) are preserved across upgrades.

## Uninstall

> **Note:** These steps have only been tested in Ubuntu 24.04 and 26.04 containers, not on a full desktop. Review before running.

```bash
systemctl --user disable --now voxtype ydotool
rm -f ~/.config/systemd/user/voxtype.service ~/.config/systemd/user/ydotool.service
systemctl --user daemon-reload
sudo apt remove voxtype
sudo rm -f /usr/local/bin/ydotool /usr/local/bin/ydotoold
sudo rm -f /etc/udev/rules.d/80-uinput.rules
sudo apt remove ydotool   # only if installed with apt (Ubuntu 26.04)
sudo udevadm control --reload-rules
rm -rf ~/.config/voxtype
rm -rf ~/.local/share/voxtype ~/.local/state/voxtype

# Optional: leave the groups added during setup. Membership in `input` lets any
# process you run read all keyboard input. Skip a group if something else needs it.
# Takes effect after you log out.
sudo gpasswd -d $USER input
sudo gpasswd -d $USER render
```
