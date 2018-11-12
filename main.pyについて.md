# pegpyのcommand
```
pegpy \<command\> options inputs  
python3 main.py \<command\> options inputs  
```

## command一覧
* parse
    * run an interactive parser
    * option(grammar)の指定が必要
    * 開発完了？
* nezcc
    * generate a cross-language parser
    * 未実装
* origami
    * transpiler
    * 開発中
* bench
    * the bench mark
    * 未実装
* json
    * output tree as json file
    * option(grammar)の指定が必要
    * 開発中

## options一覧
* `-g | --grammar <file>`
    * specify a grammar file
* `-s | --start <NAME>`
    * specify a starting rule
* `-D`
    * specify an optional value

## commandの説明
### commandの実体
commandがparseの場合はparse()が呼ばれる。  
それぞれのcommandの実体を見たい場合はそのcommandの名前を持つ関数を探す。  
仕組みはmain()を見てください。

### parse
-gもしくは--grammarで指定された文法ファイルを読み込んだparserを生成し、それを用いてparseする。  
inputsの数が0の場合は対話モードになる。  
inputsの数が1つの場合、parse結果を表示する。  
inputsの数が2つ以上の場合、parse結果のtreeの最も上のnodeに付いているtagとparseに要した時間を表示する。  
inputsの数が1つ以上の場合、inputsではファイルを指定することができる。

### origami
grammarファイルは-gもしくは--grammarを用いて指定するが、transpile先の情報が記載されているorigamiファイルはoptionを用いて指定することはしない。  
inputs中に.origamiで終わるorigamiファイルを指定すればよい。  
transpileする対象はinputs内の.origamiで終わらないファイルもしくは文字列となる。

# peppyのcommandの例
```
pegpy parse -g math.tpeg 2+3*4
pegpy json -g math.tpeg math.txt
pegpy origami -g konoha6.tpeg common.origami example.k
```