# API

## 一般

- ENTRY POINTは `http://atami.kikurage.xyz`
- レスポンスは基本的にjson

## 各種メソッド

- [画像の検索](#user-content-画像の検索)
- [画像の追加](#user-content-画像の追加)
- [画像の一覧の取得](#user-content-画像の一覧の取得)

### 画像の検索

```
GET /image/search
```

#### パラメータ

|name|description|
|---|---|
|q|クエリ文字列。複数の場合は `,` で区切る|

#### レスポンス

```json
[{
  "keywords":["LGTM"],
  "url":"http://foo/bar.jpg",
  "proxiedUrl":"http://atami.kikurage.xyz/image/XXXXXXXXXXXXXXXXXXXXXXX"
},
{
  "keywords":["LGTM"],
  "url":"http://hoge/fuga.png",
  "proxiedUrl":"http://atami.kikurage.xyz/image/YYYYYYYYYYYYYYYYYYYYYYY"
}]
```

---
### 画像の追加

```
POST /image
```

|name|description|
|---|---|
|url|画像のURL|
|tags|タグ文字列。複数の場合は `,` で区切る|

#### レスポンス

```json
[]
```

---
### 画像の一覧の取得

```
GET /image/all
```

|name|description|
|---|---|
|from|画像の開始index、デフォルトは0|
|count|取得する個数、デフォルトは20|

#### レスポンス

```json
[{
  "keywords": ["keyword1", "keyword2"],
  "url": "http://foo.buz/bar.jpeg"
}, {...
}]
```