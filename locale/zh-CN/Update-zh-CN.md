# 更新脚本
在命令行里输入以下命令即可完成更新   
```
cd /path/where/your/script/is
git reset HEAD --hard && git pull --prune
pip3 install -r requirements
```
或者重新下载脚本的zip文件后将老版本里的`config.json`复制到新版本的脚本里并执行命令`pip3 install -r requirements`   
最后根据[releases page](https://github.com/adminerest/SteamCommunityItemAutoSell/releases)检查`config.json`文件的修改变动后进行修改即可
