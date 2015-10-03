# API

## 一般

- ENTRY POINTは `(どこ?)`
- レスポンスは基本的にjson

## 各種メソッド

- [画像の検索](#user-content-画像の検索)
- [画像の追加](#user-content-画像の追加)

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
["http://foo.buz/bar.jpeg", "http://..."]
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
