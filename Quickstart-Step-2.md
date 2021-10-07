# ⏬ Step 2: Download the code

* At this point, we want to choose a place to store the files for JukeBot. For Windows, I suggest somewhere out of reach like `C:\JukeBot` on Windows, `/home/USERNAME/JukeBot` on Linux, or in your home folder on macOS.
  * We'll refer to this folder from here on out as `Jukebot/`
* Once you've got this folder created, download the latest release of the code, either via [this link](https://github.com/squigjess/JukeBot/archive/refs/heads/live.zip) _(which can also be found on the GitHub page under the green **Code** button)_, or by cloning the Git repository _(again, if you're not sure what Git is, don't worry about it. It won't affect how JukeBot is set up)_.
  * You should be left with a file called `JukeBot-live.zip`
* Extract the contents of this .zip file to `Jukebot/`. The folder should now look something like this:
```
    JukeBot/
    │
    ├─ bot.py (this is the main bot file)
    ├─ config.EXAMPLES.py (this is where your JukeBot's settings are kept)
    ├─ embed_dialogs.py
    ├─ misc_commands.py
    ├─ music_commands.py
    ├─ requirements.txt
    ├─ README.md
    └─ LICENSE
```

* Rename `config.EXAMPLES.py` to `config.py`. We'll be using this later.

This looks a little confusing, but it'll all make sense soon! All you need to worry about is `bot.py`, which is the file you'll run when you start up JukeBot, and `config.py`, which is where you'll keep some settings for JukeBot.

# [Next step: Register a Discord app](Quickstart-Step-3)