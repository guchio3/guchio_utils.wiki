# vim binding の設定
```
# jupyter vim key-bind settings
pip install jupyter_contrib_nbextensions
jupyter contrib nbextension install --user
mkdir -p $(jupyter --data-dir)/nbextensions
git clone https://github.com/lambdalisue/jupyter-vim-binding $(jupyter --data-dir)/nbextensions/vim_binding
jupyter nbextension enable vim_binding/vim_binding

## edit vim_bindings setting as I can use C-c for exitting insert mode
sed -i "s/      'Ctrl-C': false,  \/\/ To enable clipboard copy/\/\/      'Ctrl-C': false,  \/\/ To enable clipboard copy/g" $(jupyter --data-dir)/nbextensions/vim_binding/vim_binding.js
```

# docker 内で jupyter notebook を立てる時
```
jupyter notebook --ip=0.0.0.0 --port 8888 --allow-root
```