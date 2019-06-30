# はじめに

ここでは、 データ解析用 Linux サーバーにアクセスする方法を載せます。

# Windows の場合

## Windows Subsystem for Linux (WSL) を用いてLinuxを使う

Windows10 以降で使用可能になった Windows Subsystem for Linux(WSL) は、 Windows10 から Linux の実行環境を実現するサブシステムです。簡単にいうと、 Windows のアプリケーションとして Linux を実行できます。


### WSL の有効化

まず、Windows 側で Linux Subsystem を有効化します。
1. スタートボタンを右クリックし、「アプリと機能」をクリックする。
2. 右上の「プログラムと機能」をクリックする。
3. 左サイドバーの「Windows の機能の有効化または無効化」をクリックする。
4. 「Windows Subsystem for Linux (Beta)」を探して、チェックを入れます。
5. 「OK」を押すと、インストールが始まります。インストール後、再起動します。

### Ubuntu のインストール

1. Microsoft Store で「WSL」と検索する。もしくは「Ubuntu」。
2. アプリの中から「Ubuntu」を探し、インストールする。
3. インストール作業が終わったら、スタートに追加される「Ubuntu」をを起動する。
4. ユーザー名とパスワード を要求されるため、プロンプトに従って入力する。（パスワードは表示されない。）

```
Installing, this may take a few minutes...
Please create a default UNIX user account. The username does not need to match your Windows username.
For more information visit: https://aka.ms/wslusers
Enter new UNIX username: [ユーザー名]
Enter new UNIX password: [パスワード]
Retype new UNIX password: [パスワード]
passwd: password updated succsessfully
Installation successful!
To run a command as administrator (user "root"), use "sudo".
See "man sudo_root" for details.
```

### VcXsrv のインストール

Windows OS で X window (画像表示用・root用) を使用するため、「VcXsrv」をインストールします。
1. https://sourceforge.net/projects/vcxsrv/ にアクセスし、「Download」をクリックする。
2. 

### X window 動作の確認



## SSH接続して Linux サーバーにリモートログインする

`$ ssh -Y [USER_NAME]@[host.IP.Address]`

# Mac の場合

## ターミナルで Linux サーバーにリモートログインする

