# 演習のテキスト
テキストのLatex原稿はこのレポジトリの中のNoteディレクトリの下にまとめられている。
大本のファイルはSummerChallenge2019.texで、画像ファイル等も同じディレクトリに保存されている。
ujarticleクラスが使用されているため、コンパイルにはuplatexが必要であるが、.texからPDFファイルを生成するためのMakefileがあるのでターミナルで

`make`

と入力すればPDFファイルが生成されるはずである。

## 編集 コンパイル作業
作業用のディレクトリにいき、コードをダウンロードしてからtexのコンパイルまでの流れは以下の通りである。

`git clone https://github.com/tkono17/SummerChallengeKO.git`

`cd SummerChallengeKO`

`cd Note`

`make`


## Latex環境
uplatexの利用には最新のTexLive (TexLive2019)が必要である。CentOS7に標準で入っているバージョンは古いので、[TexLiveのページ](https://texwiki.texjp.org/?TeX%20Live#w628bee6)からソースファイルを取ってきてインストールする必要がある。インストールには数時間かかる。
インストールが終わったら以下のように環境変数を設定すれば使えるようになる。

`export MANPATH=/usr/local/texlive/2019/texmf-dist/doc/man:$MANPATH`

`export INFOPATH=/usr/local/texlive/2019/texmf-dist/doc/info:$INFOPATH`

`export PATH=/usr/local/texlive/2019/bin/x86_64-linux:$PATH`


