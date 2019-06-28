EASIROCで測定を行うときに必要となる操作

# EASIROCモジュールへのアクセス
`EASIROC/easiroc/easiroc 192.168.10.102 3`　でEASIROCモジュールへのアクセスが可能になる
```
$ EASIROC/easiroc/easiroc 192.168.10.102 3
（略）
I'm ： 192.168.10.102
Please select 
1. Transmit SC
2. Tranmit Read SC
3. ASIC Initialize
4. Transmit Probe
5. Connection Close
6. Start DAQ
7. Debug
input # ===>
```

|コマンド| 動作   |
|:--------|:--------|
|1 | EASIROC測定後でもオシロスコープで波形を見ることができる.|
|2 | どのチャンネルを出力するか（今回は30chのみなので、関係ないかも）|
|5 | 接続を切る|
|6 | 測定開始（）|

測定開始をすると, 以下のようになる.
```
Input output data file name : [file name].dat
Input total # of events =====>
```

# 印加電圧の設定
```
$ cd EASIROC/easiroc/easiroc_UDPcontrol
$ ./udp102
```
をeasiroc起動後に実行することで、印加電圧を設定<br>
UDP102を実行（102はipアドレスの最後のところ）<br>

|file name| setup   |
|:--------|:--------|
| 1 | HighVoltageの設定（この時打った電圧が全チャンネルに反映される.）|
| 2 | HiVolのステータス（全チャンネルにどれくらい電圧がかかっているか.）|
| 3 | 実際にかかっている電圧（下駄含む）|
| 5 | exit|

- easirocで接続してからudp102を起動
- udp102を終了してからeasirocの接続を切る（切るときはHighVolの設定を0にしてから何度か2でステータスを確認して、4V程度になったことを確認してから切る）
- 1で電圧をかける前に変な電圧がかかっていないか2でステータスを確認する.

# 測定手順
以下のようにコマンドを入力することで, 測定ができる. 複数のウィンドウを開いて作業する.
## EASIROCモジュールへアクセスする.（ウィンドウ1）
```
EASIROC/easiroc$ ./easiroc 192.168.10.102$ EASIROC/easiroc/easiroc 192.168.10.102 3
（略）
I'm ： 192.168.10.102
Please select 
1. Transmit SC
2. Tranmit Read SC
3. ASIC Initialize
4. Transmit Probe
5. Connection Close
6. Start DAQ
7. Debug
input # ===>
```
## 別ウィンドウ（ウィンドウ2）で印加電圧を設定する.
```
EASIROC/easiroc$ cd easiroc_UDPcontrol
EASIROC/easiroc/easiroc_UDPcontrol$ ./udp102
```

## ウィンドウ2でコマンド`2`を打つことで電圧の確認をする.

## 次に, 元のウィンドウ（ウィンドウ1）に戻ってコマンド`1`や`2`で確認.<br>
```
input ====> 1
input ====> 2
```

|コマンド| 動作   |
|:--------|:--------|
|1 | EASIROC測定後でもオシロスコープで波形を見ることができる.|
|2 | どのチャンネルを出力するか（今回は30chのみなので、関係ないかも）|
|5 | 接続を切る|
|6 | 測定開始|

## それからコマンド`6`で, 測定を開始する.
```
Input output data file name : [file name].dat  #ファイル名を決める
Input total # of events =====>                 #測定するイベント数を決める
```
## 測定結果の確認
別ウィンドウ（ウィンドウ3）にて
```
$ root
（rootのロゴが表示される）
root[0] .L fullcheck6.C
root[1] fullcheck6("[filenum].dat")
root[2] TBrowser tb
```
そうすると,TBrowserが起動するので,その中から[filenum].rootを探してその中の30chに保存されているプロットが測定結果になっているはず.

### ROOTファイルへの一括変換
取得したデータを.dat形式から.root形式に変換するにははfullcheck6.Cマクロを使えばできる。複数のファイルを一括して変換するのにconvert.shというスクリプトを利用できる。変換したいファイルのリストをスクリプトの最初の方にある配列変数filesに設定してスクリプトを実行すればよい。

### データファイルの解析用PCへの転送
rsync -avz sp004*.root sc@10.110.15.22
