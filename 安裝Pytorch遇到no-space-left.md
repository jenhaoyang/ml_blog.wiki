1.藉由指定不要cache dir 和指定build dir 可以解決
pip install --no-cache-dir -r .\requirements.txt --build /path/for/build

2.更換/tmp資料夾位置
export TMPDIR=/some/other/dir

或是修改/etc/environment檔案

參考:  
https://stackoverflow.com/a/31546962  
https://stackoverflow.com/questions/44270171/torch-installation-failure-no-space-left-on-device  
