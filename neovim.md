## neovim の設定各種のページ

#### 設定方法


#### gutentags
→ を参考に pylibs.tags を次のコマンドで生成 (https://github.com/ludovicchabant/vim-gutentags/issues/179)
```
ctags -R --fields=+l --languages=python --python-kinds=-iv -f ./pylibs.tags $(python -c "import os, sys; print(' '.join('{}'.format(d) for d in sys.path if os.path.isdir(d)))")
```
その後、pylibs.tags を ~/.config/nvim/ に配置し、↓ を dein.toml に追記
```
aa
```
