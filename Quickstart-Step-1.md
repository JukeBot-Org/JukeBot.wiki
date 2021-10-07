Quickstart
==========

## 📝 Step 0: The run-down
These steps will explain the below in more detail, but here's the basics of what you'll need:

* **Somewhere to host the server.** This can be any computer that stays powered on, like your personal PC, a Raspberry Pi, or a server from somewhere like DigitalOcean.
* **Some additional software.** Python3 and FFmpeg are the only two you'll need outside of the Python packages.
* **A Discord application registered for your bot.** This is also free, but requires a few important steps.
* **Optional: a Git client.** This is isn't needed for the bot to run, but it allows quick and easy updates. If you don't know what this means, don't sweat it.

##Where to next?
Once you've taken stock of the above, use the sidebar on the right, or the table of contents below, to move to the next step in the process.

# 🖥️ Step 1: Set up the server
First off, we need to prepare the server that will be running your instance of JukeBot. We'll be installing the Python runtime and the FFmpeg library. JukeBot is written with Python 3 in mind, so if you already have Python 2 installed, you'll need to install Python 3 alongside it.

The next few steps assume that you already have a server/always-on PC set up; see [Servers](Servers) if you need a hand.

## Step 1a: Install Python 3
### Windows
1. Go to **[Python.org](https://www.python.org/)**
2. Click on **Downloads**.
3. Download the **latest release** (at the time of writing, this is Python 3.10.0).
4. Open the downloaded installer.
5. Uhhhh idk, go through the installer? i dont use windows atm jklnfsdajklsdafjk

### Linux
Most Linux distributions _should_ already come with Python 3 pre-installed. Skip to the **Verifying** section below and check. If it doesn't appear to be installed, proceed with the below steps:
1. Open a terminal.
2. Use your OS's package manager to install the `python3` package. For Ubuntu, you would enter `sudo apt-get install python3`. For Arch, `sudo pacman -S python3`.

### macOS
**NOTE: I don't have access to a macOS computer, so I can't verify the below. Contributions from people with access to a macOS PC would be much appreciated!**

At the time of writing this, it looks like macOS already comes with Python 3 pre-installed. Proceed to the **Verifying** step below to check. If your macOS PC _doesn't_ have Python 3 on it already, follow the Windows steps - they should be similar.

### Verifying installation
Once we've installed Python, we can test that it functions correctly. These steps are the same across OSes.
1. Open a terminal/command prompt.
2. Type in `python3`
3. If you see something like the below, congrats! Python 3 is installed.

![A Linux terminal window showing a Python 3 prompt](https://i.imgur.com/6Itqn1R.png)

## Step 1b: Download FFmpeg
Downloading FFmpeg is much easier and is fairly similar across OSes. You'll be downloading a .ZIP file and extracting one single file to the folder on your PC/server that your bot will live in.
1. Click on the link to download the FFmpeg .zip for your OS:
| OS      |  Download link                                           | Instructions                                                                     |
| ------- | -------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Windows | [Link](https://www.gyan.dev/ffmpeg/builds/)              | Scroll down to **release builds** and download **ffmpeg-release-essentials.zip** |
| Linux   | [Link](https://johnvansickle.com/ffmpeg/)                | Download the latest **release** version, or install via your package manager     |
| macOS   | [Link](https://evermeet.cx/ffmpeg/getrelease/ffmpeg/zip) | Direct download                                                                  |

2. Once you've downloaded FFmpeg for your OS, extract the .zip folder.
3. Keep the file `ffmpeg` or `ffmpeg.exe` somewhere safe. We'll be moving this to our bot's folder towards the end of this guide.

# [Next step: Download the code](Quickstart-Step-2)