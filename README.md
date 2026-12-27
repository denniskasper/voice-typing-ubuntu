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

Set `VERSION` to the latest release from https://github.com/peteonrails/voxtype/releases (this guide was last tested with 1.4.3: in daily use on Ubuntu 26.04, and the setup commands in clean 24.04 and 26.04 containers, which cannot test the hotkey, microphone or typing). The package is a ~530 MB download and uses ~1.1 GB on disk.

```bash
VERSION=1.4.3
curl -fL -o /tmp/voxtype_latest.deb \
  "https://github.com/peteonrails/voxtype/releases/download/v${VERSION}/voxtype_${VERSION}-1_amd64.deb"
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

### 9. Enable GPU acceleration (recommended)

This speeds up transcription. See [GPU acceleration](#gpu-acceleration-vulkan--recommended) under Performance Optimization for the commands.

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

### Restarting services

```bash
systemctl --user restart voxtype
systemctl --user restart ydotool
```

## Performance Optimization

### GPU acceleration (Vulkan) — recommended

Runs inference on the GPU via Vulkan (tested on an Intel Iris Xe iGPU). This made the biggest difference — transcription dropped from ~3.4s to ~1.0s for the same audio on `small.en`.

```bash
sudo voxtype setup gpu --enable
systemctl --user restart voxtype
```

Requires `mesa-vulkan-drivers` and `libvulkan1` (pre-installed on Ubuntu 24.04).

Verify it's active:

```bash
voxtype info accel
# Should show: State: gpu, Backend: vulkan
```

**Whisper is slower on Intel Iris Xe since 1.4.2:** VoxType 1.4.0 introduced a new built-in speech engine that uses Vulkan automatically when it finds a GPU, even in the CPU build. A [fix for Intel GPUs](https://github.com/peteonrails/voxasr/issues/1) in 1.4.2 made Whisper on this engine about half as fast. On the i7-1370P / Iris Xe (`small.en`, 4.8 s clip), 1.4.3 takes ~5s, compared with ~2.4s on 1.4.1 and ~1.9s with the previous engine. If you use Whisper on an Intel GPU, switch to the previous engine: add this line to the existing `[whisper]` section of the config and restart VoxType. Only the Iris Xe has been tested. The slowdown is reported as [peteonrails/voxasr#2](https://github.com/peteonrails/voxasr/issues/2); once it is fixed, remove the line again.

```toml
runtime = "legacy"   # undocumented option, may disappear
```

### Speech models

This guide uses Parakeet Ultra. On an i7-1370P / Iris Xe it clearly beat Whisper (timings from VoxType 1.4.3, word errors from 1.4.1):

| Model                      | Download | 4.8 s clip | 11 s clip | Word errors |
| -------------------------- | -------- | ---------- | --------- | ----------- |
| **Parakeet Ultra (Q8_0)**  | ~740 MB  | ~0.2s      | ~0.4s     | 3.4%        |
| Whisper `small.en`, `legacy` engine | ~466 MB | ~1.9s | ~2.1s    | 7.3%        |
| Whisper `large-v3-turbo`   | ~1.6 GB  | —          | ~12s      | — (1.4.1; invented words, failed on one clip) |

Word errors come from only 15 short clips of read English (LibriSpeech), so treat them as a rough guide. Parakeet Ultra detects the language automatically and supports 25 European languages, including English and German.

**Switching from Whisper:** if you set up VoxType with an earlier version of this guide, download Parakeet Ultra and make it the active model:

```bash
voxtype setup --download --model parakeet-ultra-Q8_0.gguf --activate
systemctl --user restart voxtype
```

Once it works, you can delete the Whisper models (`ggml-*.bin`) you no longer need from `~/.local/share/voxtype/models/`. For example, `small.en` takes up 466 MB:

```bash
rm ~/.local/share/voxtype/models/ggml-small.en.bin
```

**Remove the old workaround:** VoxType 1.4.0 and 1.4.1 returned nothing for Parakeet recordings under about 1.3 seconds on Intel Iris Xe, so this guide recommended `runtime = "legacy"` under `[parakeet]`. This is [fixed since 1.4.2](https://github.com/peteonrails/voxasr/issues/1). After updating, delete that line from the `[parakeet]` section and restart VoxType to get the faster engine back.

### Using Whisper instead

Whisper supports more languages than Parakeet Ultra. Download a model and make it the active one:

```bash
voxtype setup --download --model small.en --activate
systemctl --user restart voxtype
```

Timings measured on an Intel i7-1370P with an older VoxType version (only `small.en` was timed; other rows are general guidance):

| Model          | Size        | Memory      | Speed (CPU) | Speed (Vulkan) | Accuracy               |
| -------------- | ----------- | ----------- | ----------- | -------------- | ---------------------- |
| tiny.en        | ~75 MB      | Low         | Fastest     | —              | Lower                  |
| base.en        | ~142 MB     | Low         | Fast        | —              | Good                   |
| **small.en**   | **~466 MB** | **~480 MB** | **~3.4s**   | **~1.0s**      | **Better**             |
| medium.en      | ~1.5 GB     | High        | Slow        | —              | High                   |
| large-v3-turbo | ~1.6 GB     | High        | Slow        | —              | High (multilingual)    |
| large-v3       | ~3.1 GB     | Very high   | Slowest     | —              | Highest (multilingual) |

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
| GPU enabled but logs show `no GPU found` | Your user may not be in the `render` group. Check with `groups $USER`. Fix: `sudo usermod -aG render $USER`, then log out and back in. |
| Hotkey stops working after re-plugging an external keyboard | VoxType did not pick the keyboard up again. Run `systemctl --user restart voxtype`. |
| No on-screen display | Expected on GNOME since 1.4.1, see [Usage](#usage). On other desktops, if the log shows `OSD frontend: none`, VoxType started before the graphical session. Use the unit from step 7, then run `systemctl --user daemon-reload && systemctl --user reenable voxtype` and `systemctl --user restart voxtype`. |
| Text appears slowly after transcription | Since 1.4.1, `type_delay_ms = 0` is raised to 10 on GNOME, which adds about 20 ms per character. Set `type_delay_ms = 1` to type faster (worked in a short test on Ubuntu 26.04), but see the next row. |
| Short dictations do not appear, log shows `(0 chars)` | Known problem with Parakeet on Intel GPUs in 1.4.0 and 1.4.1, [fixed in 1.4.2](https://github.com/peteonrails/voxasr/issues/1). [Update VoxType](#updating-voxtype). |
| Whisper became slower after updating to 1.4.2 or later | Seen on an Intel Iris Xe GPU ([voxasr#2](https://github.com/peteonrails/voxasr/issues/2)). Set `runtime = "legacy"` under `[whisper]`, see [GPU acceleration](#gpu-acceleration-vulkan--recommended). |
| No space between two dictations | Add `append_text = " "` under `[output]` in the config and restart VoxType. |
| Everything after the first capital letter is in UPPERCASE | GNOME missed the release of Shift. Use 1.4.1 or later with `type_delay_ms = 0`, or set `type_delay_ms = 10`. |

## Updating VoxType

> **Privacy:** Versions before 1.3.0 write the text you dictate to the systemd journal. Upgrading stops this but does not remove existing entries. Journal entries cannot be deleted per service; `sudo journalctl --rotate && sudo journalctl --vacuum-time=1s` clears the archived logs of the **whole system**.

```bash
# Check current version
voxtype --version

# Set VERSION to the latest release from:
# https://github.com/peteonrails/voxtype/releases
VERSION=1.4.3
curl -fL -o /tmp/voxtype_latest.deb \
  "https://github.com/peteonrails/voxtype/releases/download/v${VERSION}/voxtype_${VERSION}-1_amd64.deb"

# Stop, upgrade, restart
systemctl --user stop voxtype
sudo apt install /tmp/voxtype_latest.deb
systemctl --user start voxtype

# Re-enable GPU acceleration if needed
sudo voxtype setup gpu --enable
systemctl --user restart voxtype

# Verify
voxtype --version
systemctl --user status voxtype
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
rm -rf ~/.local/share/voxtype

# Optional: leave the groups added during setup. Membership in `input` lets any
# process you run read all keyboard input. Skip a group if something else needs it.
# Takes effect after you log out.
sudo gpasswd -d $USER input
sudo gpasswd -d $USER render
```
