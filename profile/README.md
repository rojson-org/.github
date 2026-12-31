**English** | [Português](https://github.com/rojson-org/.github/blob/main/profile/README.pt.md) | [Español](https://github.com/rojson-org/.github/blob/main/profile/README.es.md) | [Français](https://github.com/rojson-org/.github/blob/main/profile/README.fr.md) | [简体中文](https://github.com/rojson-org/.github/blob/main/profile/README.zh-CN.md) | [日本語](https://github.com/rojson-org/.github/blob/main/profile/README.ja.md) | [Deutsch](https://github.com/rojson-org/.github/blob/main/profile/README.de.md) | [Русский](https://github.com/rojson-org/.github/blob/main/profile/README.ru.md)

<a href="https://rojson.org"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/logo.svg" alt="ROJSON" width="420"></a>

**ROJSON stores and transports data in `.rojson` files. Each field name is written once, and you can open only the fields you need.**

For PHP and Laravel, Python, Node.js and other languages.

[Website](https://rojson.org) | [Quickstart](https://rojson.org/quickstart) | [Format](https://rojson.org/format) | [Examples](https://rojson.org/examples) | [Performance](https://rojson.org/performance)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-light.svg" alt="The same five records take 265 bytes in JSON, which repeats each field name, and 120 bytes in ROJSON, which writes each name once" width="760">
</picture>

## The same data, in less space

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/en-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/en-light.svg" alt="30,000 nested orders: JSON 8.30 MB, MessagePack 6.55 MB, JSON + zlib 1.20 MB, Parquet + zstd 0.86 MB, ROJSON 0.49 MB" width="680">
</picture>

[Performance](https://rojson.org/performance) has the times and the comparison with other formats. The programs in [rojson-benchmarks](https://github.com/rojson-org/rojson-benchmarks) repeat these measurements.

## Install and use

Each name opens the guide for that language.

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-laravel.svg" alt="PHP and Laravel" height="30"></a>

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

<a href="https://rojson.org/javascript"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/nodejs.svg" alt="Node.js and JavaScript" height="30"></a>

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

## Other languages

<a href="https://rojson.org/java"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/java.svg" alt="Java and Kotlin" height="30"></a>

```kotlin
implementation("org.rojson:rojson:0.5.0")
```

<a href="https://rojson.org/dotnet"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dotnet.svg" alt=".NET" height="30"></a>

```sh
dotnet add package Rojson
```

<details>
<summary><b>Go, Ruby, Dart, Swift, C, C++, Rust and the PHP extension</b></summary>
<br>

<a href="https://rojson.org/go"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/go.svg" alt="Go" height="30"></a>

```sh
go get github.com/rojson-org/rojson-go
```

<a href="https://rojson.org/ruby"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/ruby.svg" alt="Ruby" height="30"></a>

```sh
bundle add rojson
```

<a href="https://rojson.org/dart"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dart.svg" alt="Dart and Flutter" height="30"></a>

```sh
dart pub add rojson
```

<a href="https://rojson.org/swift"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/swift.svg" alt="Swift" height="30"></a>

```swift
.package(url: "https://github.com/rojson-org/rojson-swift", from: "0.5.0")
```

<a href="https://rojson.org/cpp"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/cpp.svg" alt="C and C++" height="30"></a>

```sh
conan install --requires=rojson/0.5.0
```

<a href="https://rojson.org/languages"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/rust.svg" alt="Rust" height="30"></a>

```sh
cargo add rojson
```

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-extension.svg" alt="PHP, native extension" height="30"></a>

```sh
pie install rojson/extension
```

</details>

## Before you use it

- ROJSON is at version 0.5. Until version 1.0, a file opens only in the same 0.x series that wrote it.
- For files that people read or edit by hand, JSON is the better choice. A ROJSON file needs a tool to be read.

## Take part

- Ask questions and report problems in the [main repository](https://github.com/rojson-org/rojson/issues).
- To write a library in another language, start with the [specification](https://rojson.org/format) and the [test kit](https://rojson.org/conformance.json).
- To use the logo, see the [brand page](https://rojson.org/brand).

## ☕ Help restock the coffee

ROJSON is free, but it is written on a lot of coffee. If it saved you some bytes, you can help the developer keep the supply going.

There is no ROJSON coin or token. Just coffee.

**Bitcoin** (Bitcoin network)

```
bc1qpnp7jysrfzt6j99fap3vrnxul5vxekpfem5622
```

**Ethereum** (Ethereum network) and **BNB** (BNB Smart Chain)

```
0xe5BF3EA715c946530b01451fe2AbbeC5dFC5F0C4
```

Please check the network before sending, because transfers cannot be reversed. Thank you!
