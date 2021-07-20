# Configuration
首先，将`config.example.json`文件复制一份并重命名为`config.json`   
脚本的配置文件用的是`config.json`

```
{
    "debug": false,
    "proxy": "",
    "language": "english",
    "steam_login_secure": "",
    "steam_id": "",
    "allow_to_sell_item": {
        "enable": true,
        "item_type": []
    },
    "disallow_to_sell_item" : {
        "enable": false,
        "item_type": []
    },
    "allow_to_sell_item_detail": {
        "enable": false,
        "item_detail_type": []
    },
    "disallow_to_sell_item_detail": {
        "enable": false,
        "item_detail_type": []
    },
    "price_setting": {
        "lowest_price": null,
        "highest_price": null,
        "calculation_formula": "",
        "least_sells_hours": 36,
        "hours_least_sells": 25,
        "least_sell_orders": 20,
        "least_buy_orders": 0,
        "normal_card": {
            "lowest_price": null,
            "highest_price": null
        },
        "foil_card": {
            "lowest_price": null,
            "highest_price": null
        },
        "other_item": {
            "lowest_price": null,
            "highest_price": null
        }
    }
}
```
- - -
## `debug`
### 数据类型
`boolean`
### 默认值
`false`
### 说明
是否开启debug日志   
`true: 开启, false: 不开启`
- - -
## `proxy`
### 数据类型
`string`
### 默认值
`""`
### 说明
http/https/socket5代理配置   
```
举个栗子:
"http://127.0.0.1:1087"
"https://user:pass@10.10.1.10:1080"
"socks5://127.0.0.1:1080"
```
提示：貌似socket5代理不大好使，不知道为啥。。。
- - -
## `language`
### 数据类型
`string`
### 默认值
`english`
### 说明
当前设置的Steam账号的语言   
简体中文: `schinese`, 繁体中文: `tchinese`   
这个参数非常重要，因为`allow_to_sell_item_detail.item_detail_type`和`disallow_to_sell_item_detail.item_detail_type`受到语言的影响，如果语言不一致会导致脚本与`allow_to_sell_item_detail.item_detail_type`和`disallow_to_sell_item_detail.item_detail_type`限制内容无法匹配
- - -
## `steam_login_secure`
### 数据类型
`string`
### 默认值
`""`
### 说明
当前设置的Steam账号的 `steam_login_secure` Cookie值   
这个参数必须设置   
本参数可以在浏览器中找到   
具体请百度如何在浏览器中获取Cookies值
- - -
## `steam_id`
### 数据类型
`string`
### 默认值
`""`
### 说明
需要挂售的Steam 64位ID   
这个参数必须设置
- - -
## `allow_to_sell_item.enable`
### 数据类型
`boolean`
### 默认值
`true`
### 说明
是否使用`allow_to_sell_item`   
`true: 使用, false: 不使用`
- - -
## `allow_to_sell_item.item_type`
### 数据类型
`list[int]`
### 默认值
`[]`
### 说明
允许挂售的物品的类型
值 | 名称 | 描述
--- | --- | ---
20 | TradingCard | 用来合成徽章的 Steam 集换式卡牌（非闪亮） 
21 | FoilTradingCard | 闪亮集换式卡牌（TradingCard）
3 | ProfileBackground | 在 Steam 个人资料上使用的个人资料背景
4 | Emoticon | Steam 聊天中使用的表情
5 | BoosterPack | 包含某游戏随机 3 张卡牌的补充包
6 | Consumable | 使用后消失的特殊消耗品
7 | SteamGems | 用来制作补充包的 Steam 宝石，包括成袋的宝石
8 | ProfileModifier | 修改 Steam 个人资料外观的特殊物品
10 | SaleItem | Steam 特卖期间的特殊奖励物品
11 | Sticker | Steam 聊天中使用的特殊物品（聊天贴纸）
12 | ChatEffect | Steam 聊天中使用的特殊物品（聊天室效果）
13 | MiniProfileBackground | Steam 个人资料迷你背景
14 | AvatarProfileFrame | Steam 个人资料头像边框
15 | AnimatedAvatar| Steam 个人资料动画头像

举个栗子，你想要卖普通卡牌、闪卡、聊天表情、补充包，你可以设置`"item_type": [20, 21, 4, 5]`
- - -
## `disallow_to_sell_item.enable`
### 数据类型
`boolean`
### 默认值
`false`
### 说明
是否使用`disallow_to_sell_item`   
`true: 使用, false: 不使用`
- - -
## `disallow_to_sell_item.item_type`
### 数据类型
`list[int]`
### 默认值
`[]`
### 说明
不允许挂售的物品的类型   
同`allow_to_sell_item.item_type`
- - -
## `allow_to_sell_item_detail.enable`
### 数据类型
`boolean`
### 默认值
`false`
### 说明

是否使用`allow_to_sell_item_detail`   
`true: 使用, false: 不使用`
- - -
## `allow_to_sell_item_detail.item_detail_type`
### 数据类型
`list[string]`
### 默认值
`[]`
### 说明
允许挂售的物品的详细类型   
例如`Counter-Strike: Global Offensive Trading Card`   
你可以在下图的地方找到     
<img src="https://github.com/adminerest/SteamCommunityItemAutoSell/wiki/imgs/item_detail.png" height="500px;" width="300px;"></img>   
注意，这里使用的语言必须和`language`设置的一致，否则无法匹配
- - -
## `disallow_to_sell_item_detail.enable`
### 数据类型
`boolean`
### 默认值
`false`
### 说明
是否使用`disallow_to_sell_item_detail`   
`true: 使用, false: 不使用`
- - -
## `disallow_to_sell_item_detail.item_detail_type`
### 数据类型
`list[string]`
### 默认值
`[]`
### 说明
不允许挂售的物品的详细类型   
和`allow_to_sell_item_detail.item_detail_type`一样
- - -
## `price_setting.lowest_price`
### 数据类型
`float`
### 默认值
`null`
### 说明
如果脚本计算后的买家购买价比这里设置的最低价低，物品则不会被挂售   
如果设置为`null`则表示禁用此设置
- - -
## `price_setting.highest_price`
### 数据类型
`float`
### 默认值
`null`
### 说明
如果脚本计算后的买家购买价比这里设置的最高价高，物品则不会被挂售   
如果设置为`null`则表示禁用此设置
- - -
## `price_setting.calculation_formula`
### 数据类型
`str`
### 默认值
`null`
### 说明
这个参数应填入你如何计算物品售价的公式   
这个参数必须设置   
由于代码使用的是Python的`eval()`函数来执行，因此所有Python代码都可以使用，只需最后返回一个float值的售价就行   
本脚本提供了一些函数以及一些变量以供使用
- - -
#### 变量
`highest_buy_price`: 当前求购的最高购买价   
`lowest_sell_price`: 当前挂售的最低出售价   
`total_buy_orders`: 总求购订单数   
`total_sell_orders`: 总挂售订单数   
- - -
#### 函数
`get_history_sales_num(hours: int) -> int`: `hours`小时以前到现在的总销量，返回类型: `int`   
`get_history_average_price(hours: int, weighted: bool = True) -> float`: `hours`小时以前到现在的成交均价，默认使用加权平均计算。 `weighted`: 是否使用加权平均计算，返回类型: `float`   
`get_history_highest_price(hours: int) -> float`: `hours`小时以前到现在的历史最高价，返回类型: `float`
`sales_push_back(back_num: int) -> float`: 从当前最低挂售价向后推`back_num`个挂售单后的价格，返回类型：`float`
- - -
举个栗子: `"calculation_formula": "max(sales_push_back(total_sell_orders * 0.2), get_history_average_price(720))"`   
- - -
## `price_setting.least_sells_hours`
### 数据类型
`int`
### 默认值
`36`
### 说明
如果`price_setting.least_sells_hours`以前到现在的销售量比`price_setting.hours_least_sells`小，则物品不会被挂售。
- - -
## `price_setting.hours_least_sells`
### 数据类型
`int`
### 默认值
`25`
### 说明
如果`price_setting.least_sells_hours`以前到现在的销售量比`price_setting.hours_least_sells`小，则物品不会被挂售。
- - -
## `price_setting.least_sell_orders`
### 数据类型
`int`
### 默认值
`20`
### 说明
如果当前挂售单数量小于`price_setting.least_sell_orders`，则物品不会被挂售。
- - -
## `price_setting.least_buy_orders`
### 数据类型
`int`
### 默认值
`0`
### 说明
如果当前求购单数量小于`price_setting.least_buy_orders`，则物品不会被挂售。
- - -
## `price_setting.normal_card.lowest_price`
### 数据类型
`float`
### 默认值
`null`
### 说明
如果当前挂售物品是普通集换式卡牌且脚本计算价格小于`lowest_price`，则物品不会被挂售。
- - -
## `price_setting.normal_card.highest_price`
### 数据类型
`float`
### 默认值
`null`
### 说明
如果当前挂售物品是普通集换式卡牌且脚本计算价格高于`highest_price`，则物品不会被挂售。
- - -
## `price_setting.foil_card.lowest_price`
### 数据类型
`float`
### 默认值
`null`
### 说明
如果当前挂售物品是闪卡且脚本计算价格小于`lowest_price`，则物品不会被挂售。
- - -
## `price_setting.foil_card.highest_price`
### 数据类型
`float`
### 默认值
`null`
### 说明
如果当前挂售物品是闪卡且脚本计算价格高于`highest_price`，则物品不会被挂售。
- - -
## `price_setting.other_item.lowest_price`
### 数据类型
`float`
### 默认值
`null`
### 说明
如果当前挂售物品既不是普通卡牌也不是闪卡且脚本计算价格小于`lowest_price`，则物品不会被挂售。
- - -
## `price_setting.other_item.highest_price`
### 数据类型
`float`
### 默认值
`null`
### 说明
如果当前挂售物品既不是普通卡牌也不是闪卡且脚本计算价格高于`highest_price`，则物品不会被挂售。