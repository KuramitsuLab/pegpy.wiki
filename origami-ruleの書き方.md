このページを見る前にorigamiのページを見てください。

```
re.compile(r'\$\{@([a-z0-9.]*)\((-?\w\:?-?\d?)\)\}')
```

https://docs.python.jp/3/library/re.html

@の後ろに数字のみで関数名が指定されていない場合は、InfixのときのみGroupを挿入するという意味

