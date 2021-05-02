# Welcome to the Doob Developer Wiki!
### In this, first page. I will teach you how to install Doob and develop on it.

***

1. First, you should install Python 3.8+ on your machine:

     * On Windows, go to https://www.python.org/downloads/ and download the latest version.

     * On Ubuntu (or similar OS like Pop-os), follow this guide: https://linuxize.com/post/how-to-install-python-3-8-on-ubuntu-18-04/

2. Install the Python Dependencies:
This should be super easy, with this command: `pip install -U -r requirements.txt`

3. Get a Bot Token:
Go to https://discord.dev, and create an application, after that, go to the `Bot` section, then hit `Create a Bot`. After this, copy your `Token` and paste it into your `.env` file. Your .env should be formatted like this:
```
TOKEN=
```
###### (after the =, paste in your bot token)

4. Now, move the `servercount.py`, `stat.py`, and `music.py` to the `NOT IN USE` folder.
###### Documentation for Doob Music soon.

5. You should be able to start the bot by launching the `launcher.py` script.
     * If you use VSCode, press F5 to start the bot and the debugger ;)

If you need to, change the `config.json` file with your server's id, your Supporter role ID. and your User ID.


## Any questions? Ask on the GitHub Discussion page! https://github.com/DoobDev/Doob/discussions/categories/need-help
