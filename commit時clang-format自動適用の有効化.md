# 1. `etrobocon2018`に移動する。

```
cd etrobocon2018
```

# 2. git hook用スクリプトを実行可能にする。

```
chmod 755 hooks/clang-format.hook
```

# 3. git hook用スクリプトを`.git/hooks/`に`pre-commit`という名前でコピーする。

```
cp hooks/clang-format.hook .git/hooks/pre-commit
```

これで、`git commit`時に、commitする前(pre-commit)にコード整形してくれる。