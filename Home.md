# PyUsbLamp
**PyUsbLamp** is the Mailbox Friends Alert (Dream Cheeky) Driver in Python. 

## Code
* **pyusblamp.py** is the Python version of [usblamp](https://github.com/danielkaefer/usblamp).
* **imap2usblamp.py** provides the IMAP email indicator function.
* **applog.py** provides the log functions.

### Code From Other Projects
* **libusb** folder contains the Windows version of library [libusb](http://libusb.info).
* **oauth2.py** is copied and modified from [gmail-oauth2-tools](https://github.com/google/gmail-oauth2-tools).

## Installation
1. Install from Pypi

   `pip install pyusblamp`

or

2. Install from GitHub

   `pip install git+https://github.com/onelife/PyUsbLamp.git`

## Executable
After installed, an [executable](imap2usblamp) will be at `C:\Python27\Scripts\imap2usblamp.exe` for example on Windows.

There is also a pre-built Windows version executable (**[imap2usblamp_x.xx.exe](imap2usblamp_x.xx.exe)**) built by the following command.
`pyinstaller run_imap2usblamp.spec`