# Update the script
To update the script, simply type commands below in console   
```
cd /path/where/your/script/is
git reset HEAD --hard && git pull --prune
pip3 install -r requirements
```
or redownload the zip and copy your old `config.json` (and the log files if you want) to the new version of this script and run the command: `pip3 install -r requirements`.   
Then check the [releases page](https://github.com/adminerest/SteamCommunityItemAutoSell/releases) to see if there are any changes with the `config.json` or type `diff config.json config.example.json`.