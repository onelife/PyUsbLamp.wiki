# 简介
**[imap2usblamp_x.xx.exe](../tree/master/dist)** 是 IMAP 电邮提示程序 “imap2usblamp” 的 Windows 版本可执行文件。“x.xx” 是版本号，例如 “imap2usblamp_1.18.exe”。

**[imap2usblamp_x.xx.exe](../tree/master/dist)** 使用如下命令编译。“[run_imap2usblamp.spec](run_imap2usblamp.spec)” 为编译配置文件。

`pyinstaller run_imap2usblamp.spec`


## 参数
* `-a` 或 `--add`

  添加一个 IMAP 设置并保存到[配置文件](.pyusblamp)，然后退出。

* `-s` 或 `--show`

  显示所有 IMAP 设置，然后退出。

* `-p` 或 `--port`

  设置服务器模式所使用的本机端口。默认为8888。

* `-t` 或 `--status`

  本程序默认为服务器模式，使能此参数则为客户端模式。在客户端模式下，可以传递 IMAP 密码给服务器、查看服务器状态和终止服务器运行。 

* `-l` 或 `--log`

  使能日志文件。

## 添加设置
当第一次运行本程序或使用 `-a` 参数时，设置向导会被启动。

### 使用密码访问 IMAP 服务器
以下为添加一个使用密码访问 IMAP 服务器的设置的例子。

```
d:\workspace>imap2usblamp -a

Setup IMAP service.

Please enter the following informations for IMAP_1.
Host: imap-mail.outlook.com
Mailbox: Inbox
Username: your_username@hotmail.com
Oauth2 (y/n): n
Refresh interval (in minutes): 30
LED color in RR,GG,BB (0~64): 0,64,0
Fading delay (0 for no fading): 0

IMAP: Config file "C:\Users\USERNAME\.pyusblamp" saved.
```

### 使用开放授权( OAuth )访问 IMAP 服务器
以下为添加一个使用开放授权( OAuth )访问 IMAP 服务器的设置的例子。目前只支持 Gmail。 

在开始之前，要先去 [Google API Console](https://console.developers.google.com/) 得到 OAuth **Client ID 和 Client secret**。步骤如下： 
1. 建立一个新项目（ **New project** ），然后切换到刚刚建立的项目。
2. 在左边的菜单选择 **Credentials**， 然后选择 **Oauth consent screen** 标签页。填写 **product name** （例如 “ PyUsbLamp ”）之后 save 。
3. 选择 **Credentials** 标签页，点击 **Create credentials** 并选择 **OAuth client ID**。然后选择一个 **Application type** （例如“ Other ”并在“ Name ”栏填写“ Python ”）之后 create。
4. 复制出现的 client ID 和 client secret 待用。

在输入设置的过程中，当填写完 client ID 和 client secret 之后，系统默认的浏览器会打开。使用如下步骤得到 **verification code**。
1. Choose an account （选择一个 Google 账户）
2. 点击 **Allow** 
3. 复制 verification code 并粘贴到设置向导。 

```
d:\workspace>imap2usblamp -a

Setup IMAP service.

Please enter the following informations for IMAP_2.
Host: imap.gmail.com
Mailbox: Inbox
Username: your_username@gmail.com
Oauth2 (y/n): y
Client ID: your_client_id.apps.googleusercontent.com
Client Secret: your_client_secret

Web browser will open soon. Please click "Allow access" and copy the verification code.

Verification Code: your_verification_code
Refresh interval (in minutes): 30
LED color in RR,GG,BB (0~64): 0,64,64
Fading delay (0 for no fading): 0.005

IMAP: Config file "C:\Users\USERNAME\.pyusblamp" saved.
```

### IMAP 相关设置
* host: IMAP 服务器地址
* mailbox: 要检查的邮箱名称（例如“收件箱”）
* username: 用户名
* clientid: OAuth Client ID
* secret: OAuth Client secret
* interval: 检查时间间隔

### USB 灯相关设置
* color: RGB 颜色值，范围从0到64（例如"0,32,64"）
* delay: 呼吸灯效果的颜色变化延迟。输入0为不使用呼吸灯效果。

## 显示设置
以下为显示当前所有设置的例子。关于 `search` 参数在[后面](#邮件提醒)有说明。

```
d:\workspace>imap2usblamp -s
IMAP_2:
        username = your_username@gmail.com
        search = (UnSeen Subject "PyUsbLamp")
        color = (0,64,64)
        interval = 30
        token = automatically_update
        clientid = your_client_id.apps.googleusercontent.com
        mailbox = Inbox
        delay = 0.005
        secret = your_client_secret 
        host = imap.gmail.com
IMAP_1:
        username = your_username@hotmail.com
        color = (0,64,0)
        interval = 10
        mailbox = Inbox
        delay = 0.0
        host = imap-mail.outlook.com

```

## 传递 IMAP 密码给服务器
由于本程序不保存密码，如果有一个或以上的设置使用密码访问 IMAP 服务器，那么在启动本程序的服务器模式后，要给其传递 IMAP 密码。

使用如下命令启动本程序的服务器模式：

`d:\workspace>imap2usblamp`

如果默认端口已被使用，可以用 `-p` 参数指定一个未使用的端口（例如8880）：

`d:\workspace>imap2usblamp -p 8880`

使用如下命令启动本程序的客户端模式：

`d:\workspace>imap2usbport -t` 

如果启动服务器模式时指定了端口（例如8880），那么请使用如下命令：

`d:\workspace>imap2usbport -t -p 8880`

下面是从客户端传递 IMAP 密码给服务器的一个完整的例子：

```
d:\workspace>imap2usblamp -t -p 8880

Imap2UsbLamp Status:

IMAP_2: Working
IMAP_1: Waiting password for your_username@hotmail.com

Command: password
IMAP_?: 1
Password:

ok

Imap2UsbLamp Status:

IMAP_2: Working
IMAP_1: Working

Command: exit

```

## 终止服务器运行 
以下为从客户端终止服务器运行的例子。

```
d:\workspace>imap2usblamp -t -p 8880

Imap2UsbLamp Status:

IMAP_2: Working
IMAP_1: Working

Command: stop

ok

```

## 程序日志
参数 `-l` 使能程序日志。

`d:\workspace>imap2usbport -l`

日志文件名为“ pyusblamp.log ”，并保存在当前目录。例如在上面的例子中，日志文件的路径为`d:\workspace\pyusblamp.log`。

## 邮件提醒
如果想在系统启动时自动运行本程序，可以在`C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`目录中添加一个快捷方式。该快捷方式的参数如下：
* Target （目标）: `C:\Python27\pythonw.exe C:\Python27\Scripts\imap2usblamp-script.py`
* Start in （起始位置）: `C:\Python27\Lib\site-packages\pyusblamp`

本程序的默认行为是检查在指定的邮箱（例如“收件箱”）里是否有未读邮件。在[配置文件](.pyusblamp)里手工添加 `search` 参数可以覆盖默认行为。例如下面的两个例子：

* `search = (UnSeen From "username@gmail.com")`
  检查在指定的邮箱里是否有从“ username@gmail.com ”发来的未读邮件。

* `search = (UnSeen Subject "PyUsbLamp")`
  检查在指定的邮箱里是否有主题包含“ PyUsbLamp ”的未读邮件。

如果检查结果为是，本程序将按照设置控制 USB 灯的动作。