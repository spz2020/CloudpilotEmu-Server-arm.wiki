```
apt install python python-cryptography git ldd binutils-is-llvm
git clone https://github.com/cloudpilot-emu/cloudpilot-emu
cd cloudpilot-emu/server/
pip install pyinstaller
pip install protobuf pyopenssl hexdump pywin32-ctypes pefile aiohttp macholib aiohttp-cors dnspython types-pyopenssl types-protobuf types-futures pyreadline3 mypy
pyinstaller -n cloudpilot-server cloudpilot-server.py
```