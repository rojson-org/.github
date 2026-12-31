[English](https://github.com/rojson-org) | [Português](https://github.com/rojson-org/.github/blob/main/profile/README.pt.md) | [Español](https://github.com/rojson-org/.github/blob/main/profile/README.es.md) | [Français](https://github.com/rojson-org/.github/blob/main/profile/README.fr.md) | [简体中文](https://github.com/rojson-org/.github/blob/main/profile/README.zh-CN.md) | **日本語** | [Deutsch](https://github.com/rojson-org/.github/blob/main/profile/README.de.md) | [Русский](https://github.com/rojson-org/.github/blob/main/profile/README.ru.md)

<a href="https://rojson.org"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/logo.svg" alt="ROJSON" width="420"></a>

**ROJSON は `.rojson` ファイルでデータを保存・転送します。フィールド名は一度だけ書き込まれ、必要なフィールドだけを読み込めます。**

PHP と Laravel、Python、Node.js、その他の言語に対応しています。

[ウェブサイト](https://rojson.org) | [クイックスタート](https://rojson.org/quickstart) | [フォーマット](https://rojson.org/format) | [使用例](https://rojson.org/examples) | [パフォーマンス](https://rojson.org/performance)

ドキュメントは英語です。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-light.svg" alt="同じ 5 件のレコードが、フィールド名を繰り返す JSON では 265 バイト、フィールド名を一度だけ書く ROJSON では 120 バイトになる" width="760">
</picture>

## 同じデータをより小さく

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/ja-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/ja-light.svg" alt="ネストしたデータを含む注文 30,000 件: JSON 8.30 MB, MessagePack 6.55 MB, JSON + zlib 1.20 MB, Parquet + zstd 0.86 MB, ROJSON 0.49 MB" width="680">
</picture>

処理時間と他のフォーマットとの比較は[パフォーマンス](https://rojson.org/performance)のページにあります。[rojson-benchmarks](https://github.com/rojson-org/rojson-benchmarks) のプログラムで同じ測定を再現できます。

## インストールと使い方

言語名をクリックすると、その言語のガイドが開きます。

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-laravel.ja.svg" alt="PHP, Laravel" height="30"></a>

```sh
composer require rojson/rojson
```

```php
use App\Models\Order;
use Rojson\Rojson;

Route::get('/orders', fn () => response(rojson_encode(Order::all()))
    ->header('Content-Type', Rojson::CONTENT_TYPE));
```

```php
$orders = rojson_decode(Http::get($url)->body());
```

<a href="https://rojson.org/python"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/python.svg" alt="Python" height="30"></a>

```sh
pip install pyrojson
```

```python
import rojson
from fastapi import FastAPI, Response

app = FastAPI()

@app.get("/orders")
def list_orders():
    return Response(rojson.dumps(orders), media_type="application/vnd.rojson")
```

```python
response = httpx.get(url)
orders = rojson.loads(response.content)
ids = rojson.loads(response.content, fields=["id"])
```

<a href="https://rojson.org/javascript"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/nodejs.ja.svg" alt="Node.js, JavaScript" height="30"></a>

```sh
npm install @rojson-org/rojson
```

```js
import express from "express";
import ROJSON from "@rojson-org/rojson";

const app = express();

app.get("/orders", (req, res) => {
  res.type("application/vnd.rojson").send(Buffer.from(ROJSON.stringify(orders)));
});
```

```js
const response = await fetch(url);
const orders = ROJSON.parse(await response.arrayBuffer());
```

## その他の言語

<a href="https://rojson.org/java"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/java.ja.svg" alt="Java, Kotlin" height="30"></a>

```kotlin
implementation("org.rojson:rojson:0.5.0")
```

<a href="https://rojson.org/dotnet"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dotnet.svg" alt=".NET" height="30"></a>

```sh
dotnet add package Rojson
```

<details>
<summary><b>Go、Ruby、Dart、Swift、C、C++、Rust、PHP 拡張</b></summary>
<br>

<a href="https://rojson.org/go"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/go.svg" alt="Go" height="30"></a>

```sh
go get github.com/rojson-org/rojson-go
```

<a href="https://rojson.org/ruby"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/ruby.svg" alt="Ruby" height="30"></a>

```sh
bundle add rojson
```

<a href="https://rojson.org/dart"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dart.ja.svg" alt="Dart, Flutter" height="30"></a>

```sh
dart pub add rojson
```

<a href="https://rojson.org/swift"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/swift.svg" alt="Swift" height="30"></a>

```swift
.package(url: "https://github.com/rojson-org/rojson-swift", from: "0.5.0")
```

<a href="https://rojson.org/cpp"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/cpp.ja.svg" alt="C, C++" height="30"></a>

```sh
conan install --requires=rojson/0.5.0
```

<a href="https://rojson.org/languages"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/rust.svg" alt="Rust" height="30"></a>

```sh
cargo add rojson
```

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-extension.ja.svg" alt="PHP (PIE)" height="30"></a>

```sh
pie install rojson/extension
```

</details>

## 使う前に

- ROJSON の現在のバージョンは 0.5 です。1.0 までは、書き込みに使ったものと同じ 0.x 系列でのみファイルを開けます。
- 人が直接読んだり編集したりするファイルには JSON が適しています。ROJSON ファイルを読むにはツールが必要です。

## 参加方法

- 質問や問題の報告は[メインリポジトリ](https://github.com/rojson-org/rojson/issues)へお寄せください。
- 他の言語でライブラリを作る場合は、[仕様](https://rojson.org/format)と[テストキット](https://rojson.org/conformance.json)から始めてください。
- ロゴを使う場合は、[ブランドページ](https://rojson.org/brand)をご覧ください。

## ☕ コーヒーの補充にご協力を

ROJSON は無料ですが、開発にはたくさんのコーヒーが必要です。バイト数の節約に役立ったら、開発者のコーヒー補充を手伝ってください。

ROJSON のコインやトークンはありません。あるのはコーヒーだけです。

**Bitcoin**（Bitcoin ネットワーク）

```
bc1qpnp7jysrfzt6j99fap3vrnxul5vxekpfem5622
```

**Ethereum**（Ethereum ネットワーク）と **BNB**（BNB Smart Chain）

```
0xe5BF3EA715c946530b01451fe2AbbeC5dFC5F0C4
```

送金は取り消せないため、送る前にネットワークをご確認ください。ありがとうございます！
