# Description
**imap2usblamp** is an IMAP email indicator program.

## Options
* `-a` or `--add`

  Add an IMAP setting to [config file](.pyusblamp) then exit.

* `-s` or `--show`

  Show all the IMAP settings in [config file](.pyusblamp) then exit.

* `-p` or `--port`

  Set the localhost port used for communication between server and client. 

  If not set, the default value 8888 is used.

* `-t` or `--status`

  Run **imap2usblamp** as client mode to set password, check status or stop the program. 

* `-l` or `--log`

  Enable application log. 

## Configuration
When first time run this program or run this program with option `-a`, the configuration wizard is enabled.

### Access IMAP Without OAuth 
Following is the process to setup an IMAP config without OAuth support

```
d:\workspace>imap2usblamp -a

Setup IMAP service.

Please enter the following information for IMAP_1.
Host: imap-mail.outlook.com
Mailbox: Inbox
Username: your_username@hotmail.com
Oauth2 (y/n): n
Refresh interval (in minutes): 30
LED color in RR,GG,BB (0~64): 0,64,0
Fading delay (0 for no fading): 0

IMAP: Config file "C:\Users\USERNAME\.pyusblamp" saved.
```

### Access IMAP With OAuth 
Following is the process to setup an IMAP config with OAuth support

Currently only Gmail is supported. 

Before start, please get the OAuth **Client ID and secret** from [Google API Console](https://console.developers.google.com/).
1. Create a **New project** and switch to the new project
2. Select **Credentials**; go **Oauth consent screen** tab; fill in **product name** and save
3. Go **Credentials** tab; **Create credentials** and select **OAuth client ID**; select **Application type** and create
4. Copy the client ID and secret and enter later

During the process, after entered client ID and secret the default borrower will be opened to get the **verification code**.
1. Choose an account
2. Click **Allow**
3. Copy the verification code and enter 

```
d:\workspace>imap2usblamp -a

Setup IMAP service.

Please enter the following information for IMAP_2.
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

### IMAP Options
* host: IMAP server
* mailbox: The mailbox name to monitor
* username: Email account
* clientid: OAuth Client ID
* secret: OAuth Client secret
* interval: The time interval in minutes of monitoring

### RGB LED Options
* color: RGB color value (range: 0~64)
* delay: The time interval of changing color when fading. Set to 0 for nonfading.

## Show Configuration
Following is the process to show current configuration. (`search` option is explained [here](#email-notification).)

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

## Setup Password
If you have setup an IMAP config without OAuth support, you should pass the password to the program after the server started.

The server can be started by the following command.

`d:\workspace>imap2usblamp`

If the default port number 8888 is taken by other programs, you may choose another unused port (e.g. 8880) by using option `-p`.

`d:\workspace>imap2usblamp -p 8880`

To setup password, start the client by the following command.

`d:\workspace>imap2usbport -t` 
or
`d:\workspace>imap2usbport -t -p 8880`

Following is the process to setup password.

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

If the following error occurred, please try if you can "ping" the server successfully.

```
Command: password
IMAP_?: 1
Password: 

IMAP_1 Error: [Errno -2] Name or service not known!
```

If got response from "ping", please use IP instead of URL as the host address. (E.g. replace "imap-mail.outlook.com" with "40.100.17.194" in config file, "C:\Users\USERNAME\.pyusblamp".)

```
d:\workspace> ping imap-mail.outlook.com
PING outlook-apaccentral.office365.com (40.100.17.194) 56(84) bytes of data.
64 bytes from 40.100.17.194: icmp_seq=1 ttl=237 time=80.6 ms
...
```

## Stop 
Following is the process to stop the program.

```
d:\workspace>imap2usblamp -t -p 8880

Imap2UsbLamp Status:

IMAP_2: Working
IMAP_1: Working

Command: stop

ok

```

## Application Log 
The application log can be enabled with the option `-l`.

`d:\workspace>imap2usbport -l`

A log file named "pyusblamp.log" will be generated at current directory (e.g. `d:\workspace\pyusblamp.log` for the example above).

## Email Notification
To start this program automatically, you may create a shortcut in folder `C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup` with the following settings.
* Target: `C:\Python27\pythonw.exe C:\Python27\Scripts\imap2usblamp-script.py`
* Start in: `C:\Python27\Lib\site-packages\pyusblamp`

The default behavior is to check if there is any unread email in the mailbox you selected (e.g."Inbox"). The default behavior can be changed by manually add `search` option in [config file](.pyusblamp) as the examples below. If the checking returned yes, then the program operates the USB lamp (RGB LED) as you configured.

* `search = (UnSeen From "username@gmail.com")`
  To check if there is any unread email from address "username@gmail.com" in the mailbox you selected.

* `search = (UnSeen Subject "PyUsbLamp")`
  To check if there is any unread email with subject contains "PyUsbLamp" in the mailbox you selected.