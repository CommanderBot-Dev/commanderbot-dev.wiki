1. Familiarize yourself with and install [Poetry](https://python-poetry.org/docs/) if you have not already.
2. Fork and clone [the commanderbot-dev repo](https://github.com/CommanderBot-Dev/commanderbot-dev): `git clone git@github.com:CommanderBot-Dev/commanderbot-dev.git`
3. In the root of the repo, create a [Python virtual environment](https://docs.python.org/3/library/venv.html): `python -m venv venv/commanderbot-dev`
   - You can use any path for the venv, but it is recommended to use `venv/commanderbot-dev` because:
     1. everything under `venv` is already git-ignored; and
     2. the sub-folder `commanderbot-dev` labels the venv to help distinguish it from others.
4. Activate the venv you just created (such as by opening a _new_ integrated terminal) and install dependencies: `poetry install`
5. Review `.vscode/settings.json` and adjust `python.pythonPath` if you chose a different path for your venv.
6. Review `.vscode/launch.json` and create the two files referenced: `bot.json` and `bot.token`.
   - `bot.json` should contain your bot configuration and `bot.token` should contain your secret bot token.
   - Note that these two files (as well as the `data` folder) are already git-ignored, however you may choose to create them elsewhere.
   - See [the CommanderBot readme](https://github.com/CommanderBot-Dev/commanderbot-cli#running-your-bot) for more details about configuring and running an instance of the bot.
