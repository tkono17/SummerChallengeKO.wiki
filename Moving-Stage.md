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
* pyserialをインストールする場合 : `$ sudo python -m pip install pyserial`
* minicomをインストールする場合 : `$ sudo yum install minicom`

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
## minicomを用いた動作確認

```
$ minicom -s
```
で, 「シリアルポートの設定」を選択します. 

* シリアルデバイス : `/dev/[シリアルポート番号]`
* ハードウエアフロー制御 : いいえ
に設定し直し, 名前をつけて新規保存します. これで minicom の終了です.  
minicom を起動させるときは, 
```
$ minicom [保存した名前]
```
`:Q`と入力して, `0, 0,K,K,Q`と返ってきたら、動作確認OKです. 

## stage.py を使って動かす

**＜基本的な使い方＞**

```
$ python stage.py [コマンド]  
```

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
