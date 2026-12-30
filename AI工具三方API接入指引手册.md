# AI工具三方API接入指引手册

### 一、三方中转站平台介绍

1.网址链接：

```
#进入平台网址
https://home.zycmps.cn:9004/
```

2、账号注册

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229091647613.png" alt="image-20261229091647613" style="zoom: 25%;" />



2.1、注册方式

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229091752839.png" alt="image-20261229091752839" style="zoom:25%;" />



2.2、注册信息

注册好账号密码后会跳转到登录页面登录。

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229092057988.png" alt="image-20261229092057988" style="zoom:25%;" />

2.3、首页面（如果页面是开始使用Token页面，点击“开始使用Token”）

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229092924439.png" alt="image-20261229092924439" style="zoom:25%;" />



3、快捷创建密钥（API-KEY）引导

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229093115695.png" alt="image-20261229093115695" style="zoom:25%;" />



3.1、“快速创建”指引

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229093814795.png" alt="image-20261229093814795" style="zoom:25%;" />



### 二、AI工具接入指导

#### WorkBuddy

**注：**WorkBuddy支持三方大语言模型API接入，文本到图片/视频目前不支持接入，生图/视频模型会路由到WorkBuddy后端生图模型的API，以消耗积分的方式生成图片或视频！！！

1、接入指引：

打开WorkBuddy后在左下角点击 **头像**/**用户名**；





<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229094616858.png" alt="image-20261229094616858" style="zoom:25%;" />



1.1、

在点开左下角后会出现隐藏页，在隐藏页找到“设置”选项，并点击；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229094858673.png" alt="image-20261229094858673" style="zoom:25%;" />



1.2、点击“设置”选项后会弹出页面，在页面中选中“模型”选项；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229095023279.png" alt="image-20261229095023279" style="zoom:25%;" />



1.3、点击“模型”选项后会显示模型页面，在该页面顶栏“自定义模型”点击“添加模型”选项；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229095123117.png" alt="image-20261229095123117" style="zoom:25%;" />



1.4、弹出“添加模型”弹窗后，在红框中的位置点开下拉框滑动到底部，找到“自定义”选项；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229095338560.png" alt="image-20261229095338560" style="zoom:25%;" />



1.5、找到并选中“自定义模型”后，按照下方图片中的配置单粘贴复制的信息就可以；这里的信息对应中转站中的“快速创建”选项卡下个人所选的模型的信息；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229095635329.png" alt="image-20261229095635329" style="zoom:25%;" />

1.6、配置好模型的URL、API KEY，模型名称信息后，在该页下方选中下方图片红框中选中的选项，如果选将会失去AI工具对应的功能；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229100536921.png" alt="image-20261229100536921" style="zoom:25%;" />

1.7、自定义模型信息配置完成后，点击“双环扣”测试连接状态，顶部会显示连接是否成功，如果连接成功就可以接入正常使用，如果显示连接失败，点击“双环扣”左边的选项，并检查配置清单是否和中转站信息一致；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229100907921.png" alt="image-20261229100907921" style="zoom:25%;" />

2、WorkBuddy下载链接

```
https://www.workbuddy.cn
```





#### DeepSeek-Herness

1、打开deepseek herness，点击左下角用户名会出现隐藏页；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229105506034.png" alt="image-20261229105506034" style="zoom:25%;" />



1.2、出现隐藏页后，点击“设置”选项，随后会弹出“设置”页面弹窗；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229105540049.png" alt="image-20261229105540049" style="zoom:25%;" />



1.3、在“设置”弹窗中找到“模型”选项，转到模型页；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229105608584.png" alt="image-20261229105608584" style="zoom:25%;" />



1.4、选“添加模型供应商”选项；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229105628809.png" alt="image-20261229105628809" style="zoom:25%;" />



1.5、进入模型配置后，顶部切换到“自定义模型API”选项，这里的“Provider ID”和“显示名称”自定义即可，将中转站复制好的API KEY、URL粘贴到对应的位置，确保粘贴内容无误后，点击“获取可用模型”选项就可以获取到模型；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229105930249.png" alt="image-20261229105930249" style="zoom:25%;" />

1.6、模型选好后先不要返回，“输入类型”中要勾选“文本”和“图片”，如果只勾选其中的一项，将只保持勾选的功能；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261229110303503.png" alt="image-20261229110303503" style="zoom:25%;" />

2.1、Deepseek Herness下载链接

```
https://www.deepseek.com/harness/
```



#### Codex接入教程

```
#CCSwith下载链接，如果使用CCSwith作为中转，可以下载CCSwith
https://ccswitch.io/zh/
```

1、打开CCSwith后点击OPenAI图标，第二步新建自定义转接口，在选转接口的时候选**自定义**；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261230111507418.png" alt="image-20261230111507418" style="zoom:33%;" />



1.1、“供应商”字段名称可以自己定，方便记录个人使用的转接口名称，接着配置API KEY和API请求地址（注：要加/v1）以及模型名称，配置好后保存即可；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261230105406909.png" alt="image-20261230105406909" style="zoom: 33%;" />



<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261230105540253.png" alt="image-20261230105540253" style="zoom: 33%;" />



1.2、找到“C:\users\ .codex\”，创建新文件，文件名称自定义命名，后缀为“.json”格式，将配置复制到新创建的文件中，并填写所使用的模型名称；

```python
{
  "models": [
    {
      "slug": "使用的模型名称",
      "display_name": "使用的模型名称",
      "description": "Custom DeepSeek model",
      "default_reasoning_level": "medium",
      "supported_reasoning_levels": [
        {
          "effort": "medium",
          "description": "Medium reasoning effort"
        }
      ],
      "shell_type": "shell_command",
      "visibility": "list",
      "supported_in_api": true,
      "priority": 0,
      "base_instructions": "Help the user with their coding tasks.",
      "support_verbosity": false,
      "truncation_policy": {
        "mode": "tokens",
        "limit": 10000
      },
      "experimental_supported_tools": []
    }
  ]
}
```



新建文件格式和命名同下（名称可自定义，后缀保持一致）

![image-20261230104947488](C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261230104947488.png)



1.3、找到“C:\users\ .codex\config.toml”文件并打开，添加新变量，并配置模型名称及URL；

```python
#第3行
model = "使用的模型名称"

#第8行，填写新创建文件路径（推荐填绝对路径）
model_catalog_json = '配置文件的路径'

#第15行
wire_api = "responses"#转发协议，不需要变

#第17、18行，顺序不要变
requires_openai_auth = false
supports_websockets = false

#第19行
base_url = "第三方中转API_BASE_URL"


```

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261230101652840.png" alt="image-20261230101652840" style="zoom:33%;" />

```
#添加API KEY（如果按照以上配置好后在聊天窗口无法正常聊天，在截图中第18行下方加入API KEY变量）

experimental_bearer_token = "个人中转站的API KEY"
```

1.4、以上配置完成后需要重启codex新开窗口，并检查对话框中所配置的模型是否已经可以展示出来并正常使用；

<img src="C:\Users\wjj12\AppData\Roaming\Typora\typora-user-images\image-20261230105901720.png" alt="image-20261230105901720" style="zoom:33%;" />

2、如果没有CCSwith，在不想安装的情况下可以直接修改配置文件，创建“.json”文件，并复制上述代码，在“config.toml”文件中按照上述修改或添加的部分写入文件，并添加API KEY，API KEY添加在"base_url"字段上方，配置完成后重启codex即可；





#### ClaudeCode接入教程

##### CLI接入

1、找到“..\ .claude\”文件目录，创建setting.json文件，在文件中粘贴以下配置：

```python
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "个人API KEY",
    "ANTHROPIC_BASE_URL": "API-Base-URL",#放入中转站URL，不要拼接/v1，否则会造成协议冲突导致转发失败
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "模型名称",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "模型名称",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "模型名称",
    "ANTHROPIC_MODEL": "模型名称",
    "CLAUDE_CODE_EFFORT_LEVEL": "max",
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1",
    "ENABLE_TOOL_SEARCH": "true"
  },
  "includeCoAuthoredBy": false,
  "model": "模型名称"
}

```

创建并完善好之后保存文件配置，打开终端执行“Claude”命令，如果弹出“No”和“Yes”选项，选“Yes”，进入聊天界面后执行"/model"命令，查看当前可用模型，如果可以查到添加的模型，就可以正常使用。

