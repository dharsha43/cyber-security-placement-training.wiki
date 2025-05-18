sudo apt update && sudo apt install volatility
wget https://github.com/volatilityfoundation/sample-vm/raw/master/Win7SP1x64/memdump.raw
https://github.com/volatilityfoundation/sample-vm
volatility -f memdump.raw imageinfo
volatility -f memdump.raw --profile=Win7SP1x64 pslist
volatility -f memdump.raw --profile=Win7SP1x64 netscan
volatility --info | grep Plugin
git clone https://github.com/volatilityfoundation/volatility.git
git clone https://github.com/volatilityfoundation/volatility3.git
git clone https://github.com/volatilityfoundation/volatility.git