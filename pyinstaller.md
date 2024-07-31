```
cd third_party
git clone https://github.com/pyinstaller/pyinstaller.git
cd .\pyinstaller\bootloader
git checkout refs/tags/v6.9.0
python ./waf distclean all
cd ..
pip install .
cd ..\..

pyinstaller DeviceSetupTool.spec
```
