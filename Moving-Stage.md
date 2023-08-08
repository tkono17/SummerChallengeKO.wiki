# PC Setup

## ソフトウェア

可動式ステージを動かすために、必要なソフトウエア

* **python3** : moving stageを動かすコードがpythonのため、python
* **pip**(python-pip) : pyserialをインストールするために必要
* **pyserial** : pythonでcontrollerとシリアル通信するために必要
* **minicom**

|可動ステージ||||
|:--------|:----------|:--------|:---|
|INTERFACE|RS232C     |Date Bit |8bit|
|BAUDRATE |9600       |Parity   |なし |
|DELIMIT  |CR+LF      |Stop Bit |1bit|
|フロー制御 |ハードウエア   |         |    |

### ソフトウェアの検索と、インストール

ソフトウェアの検索方法 : `$ yum search [ソフトウエア名]`

ソフトウェアのインストール : 
* pythonをインストールする場合 : `$ sudo yum install python3☆` ※☆は最新のversionの番号を選択する
* pipをインストールする場合 : `$ sudo yum install python-pip`
* pyserialをインストールする場合 : `$ python -m pip install pyserial`
* minicomをインストールする場合 : `$ sudo yum install minicom`

※`yum`はRedHat系のOSのコマンドのため、Ubuntu(Debian系のOS)などの場合は`apt`などに適宜書き換えてインストールする.

# 可動式ステージの設定

## シリアルポートの確認


### シリアルポート番号を`dmesg`で確認する方法
`$ dmesg | grep /dev/tty*`
シリアルポート番号の確認ができます.<br>
`ttyUSB`っぽい名前があったら多分それがシリアルポートと番号.<br>
※`ttyUSB`が無い場合、デバイスマネージャーで名前を確認
→名前にCOM3と書かれていたらS3がシリアルポート番号.

* `permission denied`が出る場合  
ユーザーをグループに追加する.
```
$ sudo adduser $USER dialout
$ sudo gpasswd --add ${USER} dialout 
```
1行目の`$USER`はユーザー名、2行目の`${USER}`はそのまま`${USER}`と入力する.

### シリアルポート番号を`ls`で確認する方法
```
$ ls /dev/tty*
```
`ttyUSB`っぽい名前があったら多分それがシリアルポートと番号.<br>
お茶大PC(HPXPC6)の場合は、`ttyUSB0`がシリアルポート番号.<br>

### シリアルポート番号の属性変更
さらに, `/dev/[シリアルポート番号]` の属性を変更します.
```
$ sudo chmod 666 /dev/[シリアルポート番号]
```

## minicomを用いた動作確認

1. minicomの設定をします。<br>
`-s`のオプションをつけると設定画面が開きます。<br>
```
$ sudo minicom -s
```
2. [configuratioin]画面が開きます。
```
[configuration]
Filenames and paths
File transfer protocols
Serial port setup
Modem and dialing
Screen and keyboard
Save setup as dfl
Save setup as..
Exit
```
3. 3番目の「`Serial port setup`(シリアルポートの設定)」を選択して、[Enter]キーを押します。<br>
 シリアルポートやハードウェアフロー制御の設定画面が開きます。
```
A - Serial Device : /dev/mmodem
B - Lockfile Location : /var/lock
C - Callin Program :
D - Callout Program :
E - Bps/Par/Bits : 9600 8N1
F - Hardware Flow Control : Yes
G - Software Flow Control : No
 
Change which setting?
```
4. `Change which setting?`に`A`を入力して、「`A - Serial Device`(シリアルデバイス)」の設定をします。<br>
`/dev/[シリアルポート番号]`を入力して、[Enter]キーを押します。
5. 次に、`Change which setting?`に

6. 設定内容を保存する. 

これで minicom の終了です.  
minicom を起動させるときは, 
```
$ minicom [保存した名前]
```
`Q:`と入力して, `0, 0,K,K,Q`と返ってきたら、動作確認OKです. 

## stage.py を使って動かす

**＜基本的な使い方＞**

```
$ python stage.py [コマンド]  
```
python3の場合は`$ python3 stage.py [コマンド]`と入力.

**＜コマンド一覧＞**

|入力コマンド|使い方|動作|
|:--------|:--------|:--------|
|-o|-o +/-|+/-側の原点に戻る|
|-r|-r|データリセット、現在地を原点とする|
|-mr|-mr [整数値]|今いるところから[整数値]パルス分+側へ移動|
|-ml|-ml [整数値]|今いるところから[整数値]パルス分-側へ移動|
|-pr|-pr [整数値]|絶対的な座標位置+[整数値]パルスへ移動|
|-pl|-pl [整数値]|絶対的な座標位置-[整数値]パルスへ移動|
|-s|-s|動作停止|
|-q|-q|ステージの情報を表示|
|-h|-h|コマンドの使い方表示|

**＜注意事項＞**
* 動く距離とパルスの関係は2μm/パルス.  
* 一度の操作で送ることのできるコマンドは1つ.  
* 複数送った場合、コマンド一覧の上から順に優先順位がついており、優先順位が最も高いものの動作を行う.  

`$ ./stage.py -ml 1000 -mr 20000 -s -o +` とコマンドを送っても, `-o`のみが認識されます. 

## aut_stage.exe を使って自動で動かす

実行する。
```
$ ./aut_stage.exe
```

`aut_stage.cxx`のファイルの編集をした後は、コンパイルします。
```
$ g++ aut_stage.cxx -o aut_stage.exe
```
