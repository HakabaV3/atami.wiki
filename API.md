# API

## 一般

- ENTRY POINTは `http://atami.kikurage.xyz/api/v1`
- レスポンスは基本的にjson

## 各種メソッド

- [画像の検索](#user-content-画像の検索)
- [画像の追加](#user-content-画像の追加)
- [画像の一覧の取得](#user-content-画像の一覧の取得)
- [画像の削除](#user-content-画像の削除)
- [画像のタグの追加](#user-content-画像のタグの追加)
- [画像のタグの削除](#user-content-画像のタグの削除)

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
  "tags":["LGTM"],
  "url":"http://foo/bar.jpg",
  "proxiedUrl":"http://atami.kikurage.xyz/image/XXXXXXXXXXXXXXXXXXXXXXX"
},
{
  "tags":["LGTM"],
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
""
```

---
### 画像の一覧の取得

```
GET /image/all
```

#### レスポンス

```json
[{
  "tags": ["tag1", "tag2"],
  "url": "http://foo.buz/bar.jpeg"
}, {...
}]
```

---
### 画像の削除

```
DELETE /image/:image_id
```

#### レスポンス

```json
""
```

---
### 画像のタグの追加

```
POST /image/:image_id/tag
```

|name|description|
|---|---|
|tag|タグの文字列|

#### レスポンス

```json
""
```

---
### 画像のタグの削除

```
DELETE /image/:image_id/tag
```

|name|description|
|---|---|
|tag|タグの文字列|

#### レスポンス

```json
""
```