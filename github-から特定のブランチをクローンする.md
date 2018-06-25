ブランチを切って github をバックアップ代わりに使う場合，（master 以外の) ブランチをクローンしたくなる場合があります．
例として `WorkInProg` をブランチ名とします．
この場合は， `git checkout -b WorkInProg origin/WorkInProg` のように github 上のブランチ `origin/WorkInProg` を指定して checkout します．

>      git checkout -b WorkInProg origin/WorkInProg

のようにすればOK です．

https://qiita.com/shim0mura/items/85aa7fc762112189bd73