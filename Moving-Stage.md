# Setup

お茶大PC(Linux)を用いて、可動ステージを動かす。

## ソフトウェア

可動式ステージを動かすために、必要なソフトウエア

* **pip** (python2の場合:python2-pip.noarch, python3の場合:python34-pip.noarch)
* **pyserial**
* **minicom**

**Yum**（Yellowdog Updater Modified/ ヤム）を用いたソフトウェアの検索と、インストール

* ソフトウェアの検索：`$ yum search [ソフトウエア名]`
* ソフトウェアのインストール：`$ yum install [ソフトウエア名]`

## 可動式ステージ

### 可動式ステージの設定

### シリアルポートの確認

`$ dmesg | grep /dev/tty*`
シリアルポート番号の確認ができる。


`permission denied`が出る場合
ユーザーをグループに追加する。




### minicomを用いた動作確認