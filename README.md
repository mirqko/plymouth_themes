# Plymouth Themes

Custom boot animation for linux using plymouth

| Theme      | Description                                 |
|------------|---------------------------------------------|
| `cube`     | Spinning cube animation (75 frames)         |
| `cube200`  | Longer spinning cube animation (200 frames) |
| `nintendo` | Spinning Nintendo DS boot animation         |

Nintendo preview:

<img width="500" height="500" alt="nintendo 046" src="https://github.com/user-attachments/assets/e25eed5c-65fd-4cb5-b85e-8359404f3b00" />

Cube preview:

<img width="500" height="500" alt="cube 39" src="https://github.com/user-attachments/assets/aaaa3d42-b275-41d5-a548-10b04d0953cf" />

 
## Disclaimer
 
I do not own the animations used in these themes. I found them online and
only converted them into image sequences for use with Plymouth. All rights
belong to their respective owners. If you are the owner of any of these
animations and want them credited or removed, please open an issue.

## Installation
These steps are for Ubuntu, starting from a systemthat has no Plymouth installed.

## 1. Install Plymouth

```bash
sudo apt update
sudo apt install plymouth plymouth-themes git
```

## 2. Download the themes

```bash
git clone https://github.com/mirqko/plymouth_themes.git
cd plymouth_themes
```

## 3. Copy the themes into the Plymouth folder

Copy all of them:

```bash
sudo cp -r cube cube200 nintendo /usr/share/plymouth/themes/
```

Or just one (replace `cube` with the theme you want):

```bash
sudo cp -r cube /usr/share/plymouth/themes/
```

> Keep the folder names unchanged: each `.plymouth` file points to
> `/usr/share/plymouth/themes/<theme-name>/`.

## 4. Set the theme

Register the theme (replace `cube` with `cube200` or `nintendo` if you prefer):

```bash
sudo update-alternatives --install /usr/share/plymouth/themes/default.plymouth default.plymouth /usr/share/plymouth/themes/cube/cube.plymouth 100
```

Select it as the default (pick its number from the list):

```bash
sudo update-alternatives --config default.plymouth
```

Rebuild the initramfs so the theme is used at boot:

```bash
sudo update-initramfs -u
```

## 5. Enable the splash screen in GRUB

Open the GRUB config:

```bash
sudo nano /etc/default/grub
```

Make sure this line contains `quiet splash`:

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
```

Save, then update GRUB and reboot:

```bash
sudo update-grub
sudo reboot
```

## Preview without rebooting (optional)

```bash
sudo apt install plymouth-x11
sudo plymouthd ; sudo plymouth --show-splash ; sleep 10 ; sudo plymouth quit
```

## Switch back to the default Ubuntu theme

```bash
sudo update-alternatives --config default.plymouth
sudo update-initramfs -u
```

## Uninstall a theme

```bash
sudo update-alternatives --remove default.plymouth /usr/share/plymouth/themes/cube/cube.plymouth
sudo rm -r /usr/share/plymouth/themes/cube
sudo update-initramfs -u
```


