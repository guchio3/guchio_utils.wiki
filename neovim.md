## neovim の設定各種のページ

#### 設定方法

### ctags について
#### 基本
tags を作りたい repo の home で `ctags -R` すると tags ができ、 `ctrl + ]` でジャンプできるようになる。この時 np とかの stl に関してはジャンプできないが、↓ を参考に gutentags を設定するとこれも可能になる。

#### gutentags
→ を参考に pylibs.tags を次のコマンドで生成 (https://github.com/ludovicchabant/vim-gutentags/issues/179)
このコード生成は環境毎にやるべきで、kaggle 等でサーバーを作る際は都度行う (image 化するつもりだが)
```
ctags -R --fields=+l --languages=python --python-kinds=-iv -f ./pylibs.tags $(python -c "import os, sys; print(' '.join('{}'.format(d) for d in sys.path if os.path.isdir(d)))")
```
その後、pylibs.tags を ~/.config/nvim/tags/ に配置し、↓ を dein.toml に追記 (下の書き方なら本来 lazy 用 file で管理すべきだがここまで調べるので kaggle できてないので一旦下で)
```
# ctags tools
[[plugins]]
repo = 'ludovicchabant/vim-gutentags'
on_ft = ['python']
hook_add = 'set tags+=~/.config/nvim/tags/pylibs.tags'
```
