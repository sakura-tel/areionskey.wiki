# 備考

## HTML のクラス名で `follow` という単語は使わない

広告ブロッカーで誤ってブロックされます。

## Migration の作成方法

```
npx ts-node ./node_modules/typeorm/cli.js migration:generate -n 変更の名前
```

作成されたスクリプトは、不必要な変更を含むため 除去してください。

## ローカルでテストを動かす方法

```
cp test/test.yml .config/
```

```
docker-compose -f test/docker-compose.yml up
```

を実行し、テスト用の DB と Redis を起動します。
または、空の (データが消去されてもいい) DB を準備して `.config/test.yml` を調整します。

```
yarn test
```
