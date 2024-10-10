一种更简单的生成 ImmortalWRT(OpenWRT) homeproxy 配置的方法(aka 懒人脚本)。

请从 [下载链接](https://fantastic-packages.github.io/packages/releases/23.05/packages/) 下载适用于你机器架构的 homeproxy 安装包安装，其余来源的安装包不保证可用性！

如需更新, 请先彻底卸载本地 homeproxy, 然后到上述链接中重新下载最新的安装包重新安装(请自行解决安装中出现的问题)！



另：

本脚本只负责生成界面配置，不负责检测配置是否可用！

如遇到执行错误、执行结果与预期不符等问题，请提 issue！

<br/>

<br/>

## 使用手册

推荐使用 VSCode 等编辑器更改配置内容。

1. 点击仓库右侧绿色 `<> Code` 按钮并下载zip包到你的设备上并自定义 `homeproxy_rules_definations_*.sh` 文件中的配置(下方提供详细说明);
   1. 已提供3种不同的示例配置，可酌情参考并使用
2. 把2个脚本上传到安装了 [luci-app-homeproxy](https://fantastic-packages.github.io/packages/releases/23.05/packages/) 的设备上，目录随意，并赋予其执行权限，最后执行指定脚本;

```shell
# 首先需要确保当前账户为 root，类似于：(请自行搜索解决)
root@ImmortalWrt:~#

# 安装 bash(已安装则跳过此步)
opkg update
opkg install bash

# 需要确保2个脚本在一个目录下
# 举例，将2个脚本上传至 ImmortalWRT 或 OpenWRT 系统的 /tmp 目录下之后(可使用XShell/MobaXterm/PuTTY等客户端上传)：
cd /tmp

# 修改2个脚本的权限
chmod +x homeproxy_rules.sh
chmod +x homeproxy_rules_defination.sh

# 执行脚本一键生成配置
bash homeproxy_rules.sh
```

3. 浏览器刷新 homeproxy 界面，之后：

   1. 手动添加机场订阅，并在`节点设置 - 节点` 为每个自定义节点配置相应的出站节点；

   1. 回到客户端设置
      1. 修改默认出站；
      2. 修改DNS服务器出站；
      3. 修改DNS规则出站；
      4. 调整规则集顺序(可选)

4. 保存并应用

   1. 需要注意在 `服务状态` 功能中检查 **Clash dashboard version** 是否已更新

<br/>

<br/>

### RULESET_URLS

<br/>

以下三种写法任选其一即可。***所有规则集的顺序都可以随意调整***！


#### 写法一：按照规则集合分组（规则命中展示更清晰，但标签数量较多，需要在界面上修改的配置较多）

参考 `homeproxy_rules_defination_rulesets.sh` 文件。

<br/>

#### 写法二：按照节点分组（推荐，标签数量越少需要在界面手动修改的地方就越少）

参考 `homeproxy_rules_defination_nodes.sh` 文件。

<br/>

#### 写法三：按照机场分组

参考 `homeproxy_rules_defination_airports.sh` 文件。

<br/>

#### 注意事项

```shell
# 单行写法示例，可以在 | 符号后直接回车换行
# DNS_SERVERS 写法同理
RULESET_URLS=(
  "google|https://github.com/MetaCubeX/meta-rules-dat/raw/sing/geo/geosite/google-cn.srs"
  
  # 如果使用本地规则集文件，需要确保该路径下存在该规则集文件
  "telegram|
  /etc/homeproxy/ruleset/telegram.json"
)
```

```shell
# 多行写法示例，可以在 | 符号后直接回车换行
# DNS_SERVERS 写法同理
RULESET_URLS=(
  "google|https://github.com/MetaCubeX/meta-rules-dat/raw/sing/geo/geosite/google-cn.json
  /etc/homeproxy/ruleset/googlefcm.srs
  /etc/homeproxy/ruleset/google.json"
  
  "google|
  https://github.com/MetaCubeX/meta-rules-dat/raw/sing/geo/geosite/google-cn.json
  /etc/homeproxy/ruleset/googlefcm.srs
  /etc/homeproxy/ruleset/google.json"
)
```

<br/>

***错误写法示例***

* DNS_SERVERS 错误写法同理

```shell
# 错误写法一：
RULESET_URLS=(
  "google|url
  "
)
# 错误写法二(不允许在url列表中使用注释符号 --> #)：
RULESET_URLS=(
  "google|url1
  #url2
  url3"
)
```


<br/>

<br/>

### DNS_SERVERS

在这里配置你想要使用的 ***DNS服务商***。

* 命名规则为：***"标签名|urls"***；
* ***第一条配置里的第一个url*** 会被作为默认DNS服务器选中；
* 格式与上方自定义规则集列表中的格式相同；
* url 可以是 DoH/DoT 域名，也可以是 IPv4/6 地址
* DNS 服务器可随意增删修改；

```shell
# 可以在下方添加更多
DNS_SERVERS=(
  # 会生成一条名称为 dns_server_google 的 DNS服务商
  "google|url"

  # 会生成3条名称分别为 dns_server_cloudflare_1、dns_server_cloudflare_2、dns_server_cloudflare_3 的 DNS服务商
  # 且 url 会按照顺序分配给上述3个服务商
  "cloudflare|
  url
  url2
  url3"

  "tencent|url1
  url2"

  "opendns|url"
)
```


