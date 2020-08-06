# 命令
## 执行命令

API 地址: `/api/cmd/<cmd>?token=<token>&line=<line>`

|参数|值|用途|
|:-:|:-:|:--|
|cmd|任意字符串,支持特殊符号及空格|发送给 `Bedrock Server` 执行的命令|
|token|任意字符串|Manager 的 Token|
|line (可选)|任意非负整数|指定时读取到 `line` 行输出内容便返回读取到的执行结果, 可在可确定命令返回结果行数时加快响应速度.|