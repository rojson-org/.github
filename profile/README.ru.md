[English](https://github.com/rojson-org) | [Português](https://github.com/rojson-org/.github/blob/main/profile/README.pt.md) | [Español](https://github.com/rojson-org/.github/blob/main/profile/README.es.md) | [Français](https://github.com/rojson-org/.github/blob/main/profile/README.fr.md) | [简体中文](https://github.com/rojson-org/.github/blob/main/profile/README.zh-CN.md) | [日本語](https://github.com/rojson-org/.github/blob/main/profile/README.ja.md) | [Deutsch](https://github.com/rojson-org/.github/blob/main/profile/README.de.md) | **Русский**

<a href="https://rojson.org"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/logo.svg" alt="ROJSON" width="420"></a>

**ROJSON хранит и передаёт данные в файлах `.rojson`. Имя каждого поля записывается один раз, и можно открыть только нужные поля.**

Для PHP и Laravel, Python, Node.js и других языков.

[Сайт](https://rojson.org) | [Быстрый старт](https://rojson.org/quickstart) | [Формат](https://rojson.org/format) | [Примеры](https://rojson.org/examples) | [Производительность](https://rojson.org/performance)

Документация на английском языке.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-light.svg" alt="Одни и те же пять записей занимают 265 байт в JSON, который повторяет имя каждого поля, и 120 байт в ROJSON, который записывает каждое имя один раз" width="760">
</picture>

## Те же данные, меньше места

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/ru-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/ru-light.svg" alt="30 000 заказов с вложенными данными: JSON 8,30 МБ, MessagePack 6,55 МБ, JSON + zlib 1,20 МБ, Parquet + zstd 0,86 МБ, ROJSON 0,49 МБ" width="680">
</picture>

На странице [«Производительность»](https://rojson.org/performance) приведены время работы и сравнение с другими форматами. Программы из папки [rojson-benchmarks](https://github.com/rojson-org/rojson-benchmarks) позволяют повторить эти измерения.

## Установка и использование

Нажмите на название языка, чтобы открыть руководство.

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-laravel.ru.svg" alt="PHP, Laravel" height="30"></a>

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

<a href="https://rojson.org/javascript"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/nodejs.ru.svg" alt="Node.js, JavaScript" height="30"></a>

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

## Другие языки

<a href="https://rojson.org/java"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/java.ru.svg" alt="Java, Kotlin" height="30"></a>

```kotlin
implementation("org.rojson:rojson:0.5.0")
```

<a href="https://rojson.org/dotnet"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dotnet.svg" alt=".NET" height="30"></a>

```sh
dotnet add package Rojson
```

<details>
<summary><b>Go, Ruby, Dart, Swift, C, C++, Rust и расширение для PHP</b></summary>
<br>

<a href="https://rojson.org/go"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/go.svg" alt="Go" height="30"></a>

```sh
go get github.com/rojson-org/rojson-go
```

<a href="https://rojson.org/ruby"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/ruby.svg" alt="Ruby" height="30"></a>

```sh
bundle add rojson
```

<a href="https://rojson.org/dart"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dart.ru.svg" alt="Dart, Flutter" height="30"></a>

```sh
dart pub add rojson
```

<a href="https://rojson.org/swift"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/swift.svg" alt="Swift" height="30"></a>

```swift
.package(url: "https://github.com/rojson-org/rojson-swift", from: "0.5.0")
```

<a href="https://rojson.org/cpp"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/cpp.ru.svg" alt="C, C++" height="30"></a>

```sh
conan install --requires=rojson/0.5.0
```

<a href="https://rojson.org/languages"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/rust.svg" alt="Rust" height="30"></a>

```sh
cargo add rojson
```

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-extension.ru.svg" alt="PHP (PIE)" height="30"></a>

```sh
pie install rojson/extension
```

</details>

## Перед использованием

- Текущая версия ROJSON: 0.5. До версии 1.0 файл открывается только в той же серии 0.x, в которой он был записан.
- Для файлов, которые люди читают или правят вручную, лучше подходит JSON. Чтобы прочитать файл ROJSON, нужен инструмент.

## Как участвовать

- Задавайте вопросы и сообщайте о проблемах в [основном репозитории](https://github.com/rojson-org/rojson/issues).
- Чтобы написать библиотеку на другом языке, начните со [спецификации](https://rojson.org/format) и [набора тестов](https://rojson.org/conformance.json).
- Если хотите использовать логотип, посмотрите [страницу бренда](https://rojson.org/brand).

## ☕ Помогите пополнить запас кофе

ROJSON бесплатный, но на его разработку уходит много кофе. Если он сэкономил вам немного байтов, угостите разработчика кофе.

У ROJSON нет ни монеты, ни токена. Только кофе.

**Bitcoin** (сеть Bitcoin)

```
bc1qpnp7jysrfzt6j99fap3vrnxul5vxekpfem5622
```

**Ethereum** (сеть Ethereum) и **BNB** (BNB Smart Chain)

```
0xe5BF3EA715c946530b01451fe2AbbeC5dFC5F0C4
```

Проверьте сеть перед отправкой: перевод нельзя отменить. Спасибо!
