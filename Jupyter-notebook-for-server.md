# server 上の jupyter notebook を local で触る設定
### server 側の設定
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

### 使い方
instance の global ip を使って ${global ip}:8000 とかにアクセス



# vim binding の設定
```
# jupyter vim key-bind settings
pip install jupyter_contrib_nbextensions
jupyter contrib nbextension install --user
mkdir -p $(jupyter --data-dir)/nbextensions
git clone https://github.com/lambdalisue/jupyter-vim-binding $(jupyter --data-dir)/nbextensions/vim_binding
jupyter nbextension enable vim_binding/vim_binding

## edit vim_bindings setting as I can use C-c for exitting insert mode
sed -i "s/      'Ctrl-C': false,  \/\/ To enable clipboard copy/\/\/      'Ctrl-C': false,  \/\/ To enable clipboard copy/g" /home/naoya.taguchi/.local/share/jupyter/nbextensions/vim_binding/vim_binding.js
```

# docker 内で jupyter notebook を立てる時
```
jupyter notebook --ip=0.0.0.0 --port 8888 --allow-root
```