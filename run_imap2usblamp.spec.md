# Description
This is a PyInstaller specification file used to build stand-alone executable named [imap2usblamp_x.xx.exe](imap2usblamp_x.xx.exe) on Windows.

## Install PyInstaller
`pip install pyinstaller`

## Build Executable
`pyinstaller run_imap2usblamp.spec`

The output is at `dist/imap2usblamp.exe` on Windows.

## PyInstaller Patch 
If got `NoBackendError` when running the executable (e.g. built with Python v2.7.x and PyInstaller v3.2.1), try the following patch of `pyi_rth_usb.py` (e.g. at `C:\Python27\Lib\site-packages\PyInstaller\loader\rthooks\pyi_rth_usb.py` on Windows).
```
if sys.platform == 'cygwin':
    libusb10._load_library = get_load_func('libusb10', ('cygusb-1.0', ))
    libusb01._load_library = get_load_func('libusb01', ('cygusb0', ))
    openusb._load_library = get_load_func('openusb', ('openusb', ))
else:
    # libusb10._load_library = get_load_func('libusb10', ('usb-1.0', 'libusb-1.0', 'usb'))
    # libusb01._load_library = get_load_func('libusb01', ('usb-0.1', 'usb', 'libusb0', 'libusb'))
    # openusb._load_library = get_load_func('openusb', ('openusb', ))
    pass
```