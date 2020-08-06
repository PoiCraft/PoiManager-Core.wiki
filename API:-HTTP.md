# 通用参数
API 地址: `/api/*?token=<token>&type=<type>&msg=<msg>`

|参数|值|用途|
|:-:|:-:|:--|
|token|任意字符串|Manager 的 Token|
|type (可选)|任意字符串|此操作的类型|
|msg (可选)|任意字符串|此操作的解释|

**注意!** 当 `type` 与 `msg` 同时存在时才会记录进入数据库.

示例:
* `http://127.0.0.1:5500/api/cmd/list?token=debug&line=2&type=tg_bot&msg=reqiure 'list' by gggxbbb` Tg 用户 gggxbbb 通过 Tg 机器人请求服务器告知在线的玩家.

# 命令
## 执行命令

发送一段命令给 Bedorck Server 并获得执行结果.  
API 地址: `/api/cmd/<cmd>?token=<token>&line=<line>`

|参数|值|用途|
|:-:|:-:|:--|
|cmd|任意字符串,支持特殊符号及空格|发送给 `Bedrock Server` 执行的命令|
|line (可选)|任意非负整数|指定时读取到 `line` 行输出内容便返回读取到的执行结果, 可在可确定命令返回结果行数时加快响应速度.|

示例:
* `http://127.0.0.1:5500/api/cmd/list?token=debug&line=2` 获取服务器在线玩家

# 日志
## 写日志

*非建议使用的 API, 相关日志记录建议参考 [通用参数](#通用参数)*  
向数据库中写入日志.  
API 地址: `/api/log/put/<type>/<log>?token=<token>`

|参数|值|用途|
|:-:|:-:|:--|
|type|任意字符串|日志的类型|
|log|任意字符串|日志的内容|

## 获取所有类型的日志

API 地址: 
* `/api/log/all?token=<token>` (获取所有)
* `/api/log/all/<length>?token=<token>` (指定数量)

|参数|值|用途|
|:-:|:-:|:--|
|length (可选)|任意正整数|指定获取日志的行数, 从新到旧|

## 获取指定类型的日志

API 地址: 
* `/api/log/type/<type>?token=<token>` (获取所有)
* `/api/log/type/<type>/<length>?token=<token>` (指定数量)

|参数|值|用途|
|:-:|:-:|:--|
|type|任意字符|所需日志的类型|
|length (可选)|任意正整数|指定获取日志的行数, 从新到旧|

# Manager 配置
*非建议使用的 API*

# Bedrock Server 配置
*非建议使用的 API*
