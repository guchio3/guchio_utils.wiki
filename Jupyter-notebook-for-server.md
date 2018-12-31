## server 側の設定
```
cd ~/path/to/notebook/dir/
jupyter notebook --generate-config

echo "c.NotebookApp.ip = '0.0.0.0'" | sudo tee -a ~/.jupyter/jupyter_notebook_config.py
# ↓ は → とか見て hash 生成 https://qiita.com/SaitoTsutomu/items/aee41edf1a990cad5be6
echo "c.NotebookApp.password = u'sha1:5eb65a0095f2:7768a0136f6954abbb92b2dd2e766b2ee16efe74'" | sudo tee -a ~/.jupyter/jupyter_notebook_config.py
echo "c.NotebookApp.open_browser = False" | sudo tee -a ~/.jupyter/jupyter_notebook_config.py
echo "c.NotebookApp.port = 8000" | sudo tee -a ~/.jupyter/jupyter_notebook_config.py
echo "c.NotebookApp.notebook_dir = '/home/naoya.taguchi/path/to/notebook/dir'" | sudo tee -a ~/.jupyter/jupyter_notebook_config.py
```


## 使い方
instance の global ip を使って ${global ip}:8000 とかにアクセス