# StageRig OS

**Turns a stock Ubuntu 26.04 LTS Desktop into a rig for playing music live.**

It is not a distribution and there is no ISO to download. You install ordinary
Ubuntu, and one package sets it up for low-latency audio and brings in
[StageRig](https://github.com/dguedry/stagerig), free instruments and effects,
soundfonts, and [VST Environment](https://github.com/dguedry/vstenv) for
Windows plugins. Fixes to the setup arrive with your normal updates.

## Install

Download [Ubuntu 26.04 LTS Desktop](https://ubuntu.com/download/desktop), write
it to a USB stick and start the computer from it. Connect to the network. Then
either way works:

**Let the installer do it.** On the page *What type of installation?*, choose
**Automated installation** and enter:

```
https://dguedry.github.io/stagerig-os/autoinstall.yaml
```

The installer still asks for your language, keyboard, network, disk, name and
time zone. It installs the minimal desktop (no office software), graphics
drivers and codecs, and StageRig OS at the end.

**Or install Ubuntu yourself**, choosing *Default selection* for the apps, and
run this after the first start:

```sh
wget -qO- https://dguedry.github.io/stagerig-os/install.sh | sudo bash
```

Either way, restart afterwards. The first time you log in, VST Environment
installs itself for your user (a few minutes, with a notice when it is done).
Then check the result:

```sh
stagerig-os-check
```

It only looks, and lists anything marked **FIX** or **LOOK**.

## Videos

Once it is installed, these show StageRig, the live host, from the first sound on:

- [The basics](https://youtu.be/sNTdsIjQmZ0), seven minutes: a first sound, layers, knobs and pedals, a guitar and its effects, the mixer, songs and set lists
- [Songs Deep Dive](https://youtu.be/vR5yD0FFda8): parts, charts, backing tracks, vamps and set lists
- [Backing Tracks and Vamps](https://youtu.be/uqAeEp8-8nw)
- [Program Changes: a Sound, the Part, or the Song](https://youtu.be/IduFAPcfQls)
- [More Inputs, Footswitches, Knobs and MIDI Out](https://youtu.be/2Etb9X7BH9E)
- [One Kontakt, Many Sounds](https://youtu.be/ZuyXexgpQEY): shared instruments, one plugin played by many sounds
- [Guitar and Vocals](https://youtu.be/382Ot36g-9M): a tuner, input effects, one shared reverb, the mixer and parts that fade

## What you get

| | |
|---|---|
| **StageRig** | The performance host, from its own package source, kept up to date |
| **Instruments** | Surge XT, setBfree (tonewheel organ), ZynAddSubFX, AVL Drumkits |
| **Effects** | Dragonfly Reverb, LSP, x42, Calf, Guitarix, ZamAudio |
| **Soundfonts** | FluidR3 GM and GS, MuseScore General, in `/usr/share/sounds` |
| **Windows plugins** | VST Environment, installed for each user at first login |
| **Tools** | Volume Control (pavucontrol), qpwgraph, the tablet mirror's helpers |

## What it changes

| Setting | Where | Why |
|---|---|---|
| Kernel options `preempt=full threadirqs rcu_nocbs=all` | `/etc/default/grub.d/99-stagerig.cfg` | The audio thread runs the moment it is due. These are the options Ubuntu Studio boots with |
| `usbcore.autosuspend=-1` | same file | USB audio and MIDI devices are never put to sleep |
| The USB controller your audio interface or keyboard is plugged into is answered first (priority 90; other hardware has 50) | `/usr/libexec/stagerig-os/audio-irq`, run by `/usr/lib/udev/rules.d/90-stagerig-audio-irq.rules` | A busy disk or network cannot hold up the interface. Anything else on the same controller, such as a USB disk, comes along |
| Realtime priority 95, `nice` -19 and unlimited locked memory, for every ordinary user | `/etc/security/limits.d/30-stagerig-audio.conf` | Small buffers only stay clean at realtime priority, and PipeWire takes its full priority (88, above the hardware interrupts) only with both rights. No group to join |
| PipeWire fixed at 48 kHz | `/usr/share/pipewire/pipewire.conf.d/10-stagerig.conf` | Nothing resamples; no device is reopened mid-song |
| Sound devices never suspended | `/usr/share/wireplumber/wireplumber.conf.d/51-stagerig-no-suspend.conf` | Waking one costs a click and the first notes |
| PipeWire is the JACK server for every JACK program | `/etc/ld.so.conf.d/stagerig-pipewire-jack.conf` | No `pw-jack`, no second sound server |
| `vm.swappiness = 10` | `/usr/lib/sysctl.d/90-stagerig.conf` | Samples stay in memory |
| No memory set aside for kernel crash reports | `/etc/default/grub.d/zz-stagerig-no-crashdump.cfg` | Gives back 512 MB to 4 GB, by the size of the computer |
| Ubuntu's out-of-memory daemon kept out of your session | `/usr/lib/systemd/system/user@.service.d/90-stagerig-no-oomd.conf` | It ends programs when memory is tight, and a login started it even when it was switched off |
| No "Updates Available" pop-up | `/usr/share/glib-2.0/schemas/90_stagerig-os.gschema.override` | It opened over the desktop after a login |
| `ntsync` loaded at start | `/usr/lib/modules-load.d/stagerig-os.conf` | Windows plugins use far less CPU |
| No automatic updates (apt and snap) | `/etc/apt/apt.conf.d/99stagerig-manual-updates`, `stagerig-os-hold-snap-refresh.service` | Nothing downloads or restarts during a show |
| Screen never blanks, computer never sleeps | `/etc/dconf/db/local.d/00-stagerig` | Defaults; Settings can still change them |
| Closing a laptop's lid does nothing: no sleep, and the USB ports, sound and network stay on | `/usr/lib/systemd/logind.conf.d/50-stagerig-lid.conf` | The rig can play with its lid shut. The screen may lock; what is running carries on. Leave the vents clear, and do not put it in a bag switched on |
| Background jobs off: the out-of-memory daemon, crash reports, printer search, modem probing, and the timers for firmware lists, the manual index, apt and the weekly disk trim | listed in `/var/lib/stagerig-os/quieted` | Each wakes when it likes, and one missed while the computer was off runs just after you switch it on. `stagerig-os-update` trims the disk and refreshes the firmware list instead |
| Wifi power saving off | `/etc/NetworkManager/conf.d/stagerig-wifi-powersave-off.conf` | The radio stays awake, so the tablet does not pause |
| SSH on, with a password or a key | Ubuntu's `openssh-server`, with its own settings | The rig can be reached from another computer, with no screen or keyboard on it |
| Remote desktop (RDP) installed, off until you set it up | `sudo stagerig-os-remote-desktop` | It needs a password that only you can choose |
| File indexer off | masked in `/etc/systemd/user` | It reads whole sample libraries whenever it likes |

It also gives the computer the StageRig look. All of it is a default that
**Settings ▸ Appearance** can change:

| | |
|---|---|
| Wallpaper, on the desktop and the lock screen, cut to the shape of your screen | `/usr/share/backgrounds/stagerig-os/` |
| Dark style with the orange accent | `/usr/share/glib-2.0/schemas/90_stagerig-os.gschema.override` |
| The dock: StageRig, VST Environment, Volume Control, qpwgraph, the browser and the file manager, and no drives | same file |
| The same four launchers added to a dock you have already rearranged, once each; take one out and it stays out | `/usr/libexec/stagerig-os/pin-dock`, at login |
| VST Environment's Windows C: drive in the file manager's sidebar and in Open and Save windows, added once after VST Environment first runs; remove it and it stays removed | `/usr/libexec/stagerig-os/bookmark-c-drive`, at login |
| Boot, shutdown and disk-password screens: the StageRig wordmark over a spinner | Plymouth theme `stagerig` in `/usr/share/plymouth/themes` |
| The wordmark on the login screen | `/usr/share/stagerig-os/logo.svg` |

The wallpaper comes in six shapes (16:9, 16:10, 3:2, 4:3, 21:9 and 32:9), so
the wordmark sits in the corner on every screen. The one nearest your main
screen is chosen when you log in and whenever a screen is connected. Pick any
other wallpaper in Settings and yours is left alone.

The wordmark and the wallpaper's parts are in [branding/](branding/);
`scripts/make-wallpapers` cuts the shapes when the package is built. The logo
the computer's maker shows when it is switched on comes from its firmware and
is not changed.

The buffer size is not set here: StageRig sets it while it runs (**Audio...** ▸
*LEVEL AND LATENCY*, 128 samples by default) and holds the processor at full
speed.

`install.sh` also removes office, mail and games if they are installed
(`--keep-desktop-apps` leaves them) and installs the NVIDIA driver when there
is an NVIDIA card.

## Updates

Because nothing updates by itself, do it when it suits you, not before a show:

```sh
sudo stagerig-os-update
```

That updates Ubuntu, StageRig, StageRig OS, snaps and Flatpaks (VST Environment
is one), and trims the disk. The ordinary way works too, for everything but the
snaps, the Flatpaks and the trim:

```sh
sudo apt update && sudo apt upgrade
```

`stagerig-os-check` reminds you after thirty days, and says when a newer
StageRig OS is out.

To know that, the computer asks library.stagerig.org after you log in, at most
once a day. It sends StageRig OS's version, the distribution's name (`ubuntu`)
and a random number made once for this computer, and nothing else. The library
counts the computers that ask; it keeps a keyed hash of the number, never the
number or your address. Nothing is installed by it. To switch it off:

```sh
sudo mkdir -p /etc/stagerig-os && sudo touch /etc/stagerig-os/no-update-check
```

## Reaching it from another computer

SSH is on from the start. Log in with your user name and password:

```sh
ssh you@computer-name.local
```

`stagerig-os-check` shows the exact line for your rig. To use a key instead of
the password, run `ssh-copy-id` with the same address once. If you have switched
on Ubuntu's firewall (it is off by default), let SSH through with
`sudo ufw allow ssh`.

Anyone on the same network can try to log in, so choose a good password. To
switch SSH off, and keep it off through updates:

```sh
sudo systemctl disable --now ssh.socket ssh.service
```

### Moving your Windows plugins to it

On the old computer, open VST Environment ▸ ☰ ▸ **Copy to another computer…** ▸
**Send over the network (SSH)** and give it the same address. When VST
Environment next opens on the rig, it offers to finish. It is a move: the old
computer can no longer use that environment.
[More about it](https://github.com/dguedry/vstenv#moving-to-a-new-computer).

### Its desktop, over RDP

Run this once on the rig, or over SSH:

```sh
sudo stagerig-os-remote-desktop
```

It asks you to choose a name and password for connecting, and switches on
GNOME's **Remote Login**. Then connect to `computer-name.local` with any RDP
program (Remote Desktop Connection on Windows, the Windows App on a Mac or
tablet, Remmina on Linux). Nobody has to be logged in at the rig. The name and
password you chose open its login screen; log in there as usual and you are on
your own desktop, with your home folder, plugins and StageRig setups.

One user has one desktop at a time. If you are already logged in at the rig,
the login screen says so and offers **Force Stop**, which ends that session and
everything running in it, StageRig included. **Never do that during a show.** To
see and control the session that is already running, switch on **Desktop
Sharing** in **Settings ▸ System ▸ Remote Desktop** instead.

`sudo stagerig-os-remote-desktop off` switches Remote Login off. With Ubuntu's
firewall on, let it through with `sudo ufw allow 3389/tcp`.

## The realtime kernel, if you want it

The normal kernel, set up as above, is enough for most rigs. If small buffers
still drop out under load, try Ubuntu's realtime kernel:

```sh
sudo stagerig-os-realtime-kernel        # install it; restart afterwards
sudo stagerig-os-realtime-kernel off    # back to the normal kernel
```

It answers more evenly under load and is a little slower overall, so compare the
ERR column of `pw-top` with both. It updates with everything else. The normal
kernel stays installed: should the computer not start, hold Shift or press Esc
as it starts and choose it under *Advanced options*. It is not for computers
that use NVIDIA's own graphics driver, and the command says so.

## When your audio interface arrives

Any class-compliant USB interface works without a driver. Plug it in, open
**Volume Control** ▸ *Configuration* and give it the **Pro Audio** profile, so
every channel is available. Then choose it in StageRig's **Audio...** window.
Run `stagerig-os-check`, then play your heaviest setup while watching the ERR
column of `pw-top`; it should stay at 0. If it does not, raise the buffer one
step.

## Changing or removing it

- To change a PipeWire or WirePlumber setting, copy the file from `/usr/share`
  to the same place under `/etc` and edit the copy.
- `sudo apt purge stagerig-os` removes every setting above and restores
  automatic updates. StageRig, the plugins, VST Environment and the SSH server
  (`openssh-server`) stay; remove them separately if you want to.
  Remote desktop stays on too if you set it up: run
  `sudo stagerig-os-remote-desktop off` first.

## Building it

```sh
sudo apt install build-essential debhelper plymouth-theme-spinner python3-pil
dpkg-buildpackage -b -us -uc          # ../stagerig-os_<version>_all.deb
sudo ./install.sh --deb ../stagerig-os_*_all.deb    # try it on a fresh Ubuntu
```

A release is a version in `debian/changelog` and a matching tag (`v0.1.0`).
The workflow builds the package, attaches it to the release, and publishes the
signed apt repository, `install.sh` and `autoinstall.yaml` to GitHub Pages. It
needs the repository secret `STAGERIG_REPO_SIGNING_KEY` (an armored private
GPG key with no passphrase) and Pages set to deploy from GitHub Actions. The
key is this repository's own, separate from StageRig's.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
