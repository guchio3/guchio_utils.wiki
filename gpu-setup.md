## gpu の環境構築方法
### cuda9.0
```
sudo apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/7fa2af80.pub  
wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/cuda-repo-ubuntu1604_9.0.176-1_amd64.deb
sudo dpkg -i cuda-repo-ubuntu1604_9.0.176-1_amd64.deb
sudo apt-get update
sudo apt-get install cuda-9.0
sudo apt-get install cuda-drivers
sudo reboot
sudo apt autoremove
sudo apt clean

# .bashrcに、以下を追加
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64
```

### cudnn7
```
# を参考にしたの３つをインストール → https://qiita.com/JeJeNeNo/items/05e148a325192004e2cd
 * Runtime
 * Developer
 * Code Samples and User Guide
```