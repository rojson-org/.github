[English](https://github.com/rojson-org) | [Português](https://github.com/rojson-org/.github/blob/main/profile/README.pt.md) | [Español](https://github.com/rojson-org/.github/blob/main/profile/README.es.md) | [Français](https://github.com/rojson-org/.github/blob/main/profile/README.fr.md) | **简体中文** | [日本語](https://github.com/rojson-org/.github/blob/main/profile/README.ja.md) | [Deutsch](https://github.com/rojson-org/.github/blob/main/profile/README.de.md) | [Русский](https://github.com/rojson-org/.github/blob/main/profile/README.ru.md)

<a href="https://rojson.org"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/logo.svg" alt="ROJSON" width="420"></a>

**ROJSON 使用 `.rojson` 文件存储和传输数据。每个字段名只写一次，也可以只读取所需的字段。**

支持 PHP 和 Laravel、Python、Node.js 及其他语言。

[网站](https://rojson.org) | [快速开始](https://rojson.org/quickstart) | [格式](https://rojson.org/format) | [示例](https://rojson.org/examples) | [性能](https://rojson.org/performance)

文档为英文。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-light.svg" alt="同样的五条记录，JSON 重复每个字段名，占 265 字节；ROJSON 每个字段名只写一次，占 120 字节" width="760">
</picture>

## 同样的数据，更小的体积

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/zh-CN-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/zh-CN-light.svg" alt="30,000 个含嵌套数据的订单: JSON 8.30 MB, MessagePack 6.55 MB, JSON + zlib 1.20 MB, Parquet + zstd 0.86 MB, ROJSON 0.49 MB" width="680">
</picture>

[性能](https://rojson.org/performance)页面列出了耗时以及与其他格式的对比。可以用 [rojson-benchmarks](https://github.com/rojson-org/rojson-benchmarks) 中的程序重复这些测试。

## 安装与使用

点击语言名称可打开对应的指南。

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-laravel.zh-CN.svg" alt="PHP, Laravel" height="30"></a>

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

<a href="https://rojson.org/javascript"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/nodejs.zh-CN.svg" alt="Node.js, JavaScript" height="30"></a>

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

## 其他语言

<a href="https://rojson.org/java"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/java.zh-CN.svg" alt="Java, Kotlin" height="30"></a>

```kotlin
implementation("org.rojson:rojson:0.5.0")
```

<a href="https://rojson.org/dotnet"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dotnet.svg" alt=".NET" height="30"></a>

```sh
dotnet add package Rojson
```

<details>
<summary><b>Go、Ruby、Dart、Swift、C、C++、Rust 和 PHP 扩展</b></summary>
<br>

<a href="https://rojson.org/go"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/go.svg" alt="Go" height="30"></a>

```sh
go get github.com/rojson-org/rojson-go
```

<a href="https://rojson.org/ruby"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/ruby.svg" alt="Ruby" height="30"></a>

```sh
bundle add rojson
```

<a href="https://rojson.org/dart"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dart.zh-CN.svg" alt="Dart, Flutter" height="30"></a>

```sh
dart pub add rojson
```

<a href="https://rojson.org/swift"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/swift.svg" alt="Swift" height="30"></a>

```swift
.package(url: "https://github.com/rojson-org/rojson-swift", from: "0.5.0")
```

<a href="https://rojson.org/cpp"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/cpp.zh-CN.svg" alt="C, C++" height="30"></a>

```sh
conan install --requires=rojson/0.5.0
```

<a href="https://rojson.org/languages"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/rust.svg" alt="Rust" height="30"></a>

```sh
cargo add rojson
```

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-extension.zh-CN.svg" alt="PHP (PIE)" height="30"></a>

```sh
pie install rojson/extension
```

</details>

## 使用前须知

- ROJSON 目前为 0.5 版。在 1.0 版之前，文件只能用写入它的同一 0.x 系列打开。
- 如果文件需要人工阅读或编辑，JSON 更合适。ROJSON 文件需要借助工具才能阅读。

## 参与项目

- 在[主仓库](https://github.com/rojson-org/rojson/issues)提问和报告问题。
- 如需用其他语言编写库，请先阅读[规范](https://rojson.org/format)并使用[测试套件](https://rojson.org/conformance.json)。
- 如需使用 Logo，请查看[品牌页面](https://rojson.org/brand)。

## ☕ 帮忙补充咖啡库存

ROJSON 是免费的，但开发它要喝很多咖啡。如果它帮你省下了一些字节，欢迎请开发者喝杯咖啡。

ROJSON 没有发行任何代币，只有咖啡。

**Bitcoin**（Bitcoin 网络）

```
bc1qpnp7jysrfzt6j99fap3vrnxul5vxekpfem5622
```

**Ethereum**（Ethereum 网络）和 **BNB**（BNB Smart Chain）

```
0xe5BF3EA715c946530b01451fe2AbbeC5dFC5F0C4
```

转账无法撤销，发送前请确认网络。谢谢！
