### MacOS(UNIX) 環境動作例

![dps-himekuri](https://github.com/takkii/dps-himekuri/blob/main/image/himekuri2.jpg)

### Windows 環境動作例

![dps-himekuri](https://github.com/takkii/dps-himekuri/blob/main/image/windows3.jpg)

> ※ TwitterでWindowsだとdenops.vimが起動しないことをつぶやくと

> [Issues](https://github.com/vim-denops/denops.vim/commit/b83cf1443257cb224c907c2dbcbd6f1459e2c11b)として対応してくださいました。

> 迅速な対応でした。ありがとうございます。

#### dein.toml (設定例)

```markdown
[[plugins]]
repo = 'vim-denops/denops.vim'

[[plugins]]
repo = 'takkii/dps-himekuri'
```

#### .vimrcなど (dein.tomlに登録したらいらない設定です)

```markdown
git clone git@github.com:takkii/dps-himekuri.git

set runtimepath^=~/dps-himekuri
or
set runtimepath+=~/dps-himekuri
```

#### 注意

```markdown
1. :echo executable('deno')
Vim/Neovimで実行後、1を返すかどうか確かめます

2. ~ v1.0.3
dein管理で上記dein.tomlの内容を追加後、
起動時に未インストール対象のプラグインをインストールする設定を、
.vimrcなどで書いてあればdenops版日めくりは時刻を表示します。

3. このプラグインは、それほど大がかりなモノではないです。
動作確認やタイムスタンプ、デジタルクロックとして使えます。
```

### 最新

> DENOPS_VERSION : https://deno.land/x/denops_std@v6.4.0/mod.ts

```markdown
:Himekuri

# 時刻を表示します、:messageに表示されます。
```

#### VimScriptでも作ってみました (v1.1.3)

```markdown
cd $HOME

git clone git@github.com:takkii/dps-himekuri.git
```

#### init.vim or .vimrc

```vim
"himekuri.vim
if filereadable(expand('~/dps-himekuri/autoload/himekuri.vim'))
  source ~/dps-himekuri/autoload/himekuri.vim
endif
```

> call Himekuri()

※ :messageに表示されません。

### scoop install

```markdown
# or shorter
iwr -useb get.scoop.sh | iex
```

> scoop install deno

#### 古いバージョンでメッセージあり

```markdown
error: Uncaught TypeError: hasOwn is not a function
```

> deno upgrade

※ denoを最新にすると、メッセージが消えます。

![dps-himekuri](https://github.com/takkii/dps-himekuri/blob/main/image/himekuri_vim.gif)

※ [denops-std](https://deno.land/x/denops_std@v1.0.0-beta.2)、importを更新するときに確認しよう。