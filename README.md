# General Setting for Mac

- Ver. 1.0: Sep 7, 2020
- Ver. 1.1: Aug 10, 2021
- Ver. 1.2: Jul 25, 2022
- Ver. 1.3: Dec 15, 2026
  - Ver. 1.3.1: Dec 20, 2026

## Install

### VSCode

https://code.visualstudio.com

### Google Chrome

https://www.google.com/chrome/

### Logi Options+

https://www.logitech.com/en-us/software/logi-options-plus.html

### Google Japanese Input

https://www.google.co.jp/ime/

### Slack

https://slack.com/intl/en-us/downloads/mac

### Claude

https://claude.ai

## Terminal

### Homebrew

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### GitHub

```
git config --global user.name cirusthenter
git config --global user.email cirus@thenter.jp
git config --global core.editor vim
git config --global merge.tool vimdiff
```

#### SSH Key

Create a key. Press Enter for the default location, then set a passphrase.

```sh
ssh-keygen -t ecdsa -b 384
```

Copy the public key.

```sh
pbcopy < ~/.ssh/id_ecdsa.pub
```

Open https://github.com/settings/ssh/new, paste it with the key type `Authentication Key`, and save.

## Other Settings

### Google Japanese Input

<img width="637" alt="image" src="https://user-images.githubusercontent.com/47409332/180756676-d1b3fa7d-9dd1-47e2-a4ba-7207b5f28157.png">

<img width="637" height="715" alt="image" src="https://github.com/user-attachments/assets/ffb1902b-16fb-4067-95e8-03615e752f11" />

### Visual Studio Code

#### Launching fron the Command Line

- Launch VS Code.
- Open the Command Palette (Cmd+Shift+P) and type 'shell command' to find the Shell Command: Install 'code' command in PATH command.

#### Settings Sync

- Open the Command Palette (Cmd+Shift+P) and type 'Settings Sync: Turn on...' to find the `Settings Sync: Turn on...` command.
- Select `Sign in & Turn on` with GitHub Account.
- Settings, Extensions, Fonts and so on are automatically synced.

### iCloud Drive

#### Desktop & Documents Folders

Off unless turned on, so check it on a new Mac.

- Open System Settings > (your name) > iCloud > Drive.
- Turn on `Desktop & Documents Folders`.

`~/Desktop` and `~/Documents` then sync to iCloud, with the same paths in Terminal. Everything else in the home directory (`~`) stays local, so keep Git repositories outside these two folders, e.g. in `~/Projects`.

iCloud Drive itself is at:

```sh
cd ~/Library/Mobile\ Documents/com~apple~CloudDocs
```

### Internet Accounts

Activate all internet accounts manually.
