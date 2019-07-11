# PC Setup

## ソフトウェア

可動式ステージを動かすために、必要なソフトウエア

* **pip**  
   (python2の場合 : python2-pip.noarch, python3の場合 : python34-pip.noarch)
* **pyserial**
* **minicom**

|可動ステージ||||
|:--------|:----------|:--------|:---|
|INTERFACE|RS232C     |Date Bit |8bit|
|BAUDRATE |9600       |Parity   |なし |
|DELIMIT  |CR+LF      |Stop Bit |1bit|
|フロー制御 |ハードウエア   |         |    |

**Yum**（Yellowdog Updater Modified/ ヤム）を用いたソフトウェアの検索と、インストール

* ソフトウェアの検索：`$ yum search [ソフトウエア名]`
* ソフトウェアのインストール：`$ yum install [ソフトウエア名]`


# 可動式ステージの設定

## シリアルポートの確認

`$ dmesg | grep /dev/tty*`
シリアルポート番号の確認ができます.  

* `permission denied`が出る場合  
ユーザーをグループに追加します.
```
$ sudo adduser $USER dialout
$ sudo gpasswd --add ${USER} dialout 
```
さらに, `/dev/[シリアルポート番号]` の属性を変更します.
```
$ sudo chmod 666 /dev/[シリアルポート番号]
```




### minicomを用いた動作確認