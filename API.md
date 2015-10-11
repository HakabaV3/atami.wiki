# API

## 一般

- ENTRY POINTは `http://atami.kikurage.xyz/api/v1`
- レスポンスは基本的にjson

## 各種メソッド

- [画像の検索](#user-content-画像の検索)
- [画像の取得](#user-content-画像の取得)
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
### 画像の取得

```
GET /image/:image_id
```

#### パラメータ

|name|description|
|---|---|
|w|画像の横幅(0 ~ オリジナルの横幅)。デフォルトはオリジナルの横幅|
|h|画像の高さ(0 ~ オリジナルの高さ)。デフォルトはオリジナルの高さ|
|stretch|画像の縮小方法の指定。 `normal` , `cover` , `contain` から選択。デフォルトは `normal`|
|q|画質。 `high` , `medium` , `low` から選択。デフォルトは `medium`|

##### stretchについて

[サンプル画像(w821 x h565)](http://atami-dev.kikurage.xyz/api/v1/image/561a75c556220a112fcb574f)

- **normal**（[サンプル：?w=200&h=500&stretch=normal](http://atami-dev.kikurage.xyz/api/v1/image/561a75c556220a112fcb574f?w=200&h=500&stretch=normal)）

  指定されたサイズ通りに変形する。アスペクト比は保持されない。

- **contain**（[サンプル：?w=200&h=500&stretch=contain](http://atami-dev.kikurage.xyz/api/v1/image/561a75c556220a112fcb574f?w=200&h=500&stretch=contain)）

  アスペクト比を保持したまま、指定されたサイズに収まるよう縮小する。
  はみ出した部分は切り捨てられる。

  サンプルの場合、高さを500に合わせると横がはみ出してしまうため、横幅を200に合わせている。
  
- **cover**（[サンプル：?w=200&h=500&stretch=cover](http://atami-dev.kikurage.xyz/api/v1/image/561a75c556220a112fcb574f?w=200&h=500&stretch=cover)）

  アスペクト比を保持したまま、指定されたサイズを埋め尽くすよう縮小する。
  はみ出した部分は切り捨てられる。

  `cover` を指定するには `w` と `h` をどちらも指定する必要がある。（指定しない場合、 `contain` と同様の挙動になる）

  サンプルの場合、高さを500に合わせると横がはみ出してしまうため、はみ出した部分を切り捨てている。


#### レスポンス

画像のバイナリデータ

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