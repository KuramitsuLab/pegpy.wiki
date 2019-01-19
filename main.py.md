# pegpyのcommand
```
pegpy <command> options inputs  
python3 main.py <command> options inputs  
```

## command一覧
* parse
    * run an interactive parser
    * option(grammar)の指定が必要
    * 開発完了
* nezcc
    * generate a cross-language parser
    * 開発前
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

## commandの説明
### commandの実体
commandがparseのとき、parse()が呼ばれます。\
それぞれのcommandの実体を見たい場合はそのcommandの名前を持つ関数を探して下さい。\
仕組みはmain()を見てください。

### parse
-gもしくは--grammarで指定された文法ファイルを読み込んだparserを生成し、それを用いてparseします。\
inputsの数が0の場合は対話モードになります。\
inputsの数が1つの場合、parse結果を表示します。\
inputsの数が2つ以上の場合、parse結果のtreeの最も上のnodeに付いているtagとparseに要した時間を表示します。\
inputsの数が1つ以上の場合、inputsにはファイルを指定することができます。

### origami
grammarファイルは-gもしくは--grammarを用いて指定するが、transpile先の情報が記載されているorigamiファイルの指定はoptionを用いません。\
詳しくはorigamiの記事を見て下さい。

# peppyのcommandの例
```
pegpy parse -g math.tpeg 2+3*4
pegpy json -g math.tpeg math.txt
pegpy origami -g konoha6.tpeg common.origami example.k
```