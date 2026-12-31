[English](https://github.com/rojson-org) | [Português](https://github.com/rojson-org/.github/blob/main/profile/README.pt.md) | [Español](https://github.com/rojson-org/.github/blob/main/profile/README.es.md) | [Français](https://github.com/rojson-org/.github/blob/main/profile/README.fr.md) | [简体中文](https://github.com/rojson-org/.github/blob/main/profile/README.zh-CN.md) | [日本語](https://github.com/rojson-org/.github/blob/main/profile/README.ja.md) | **Deutsch** | [Русский](https://github.com/rojson-org/.github/blob/main/profile/README.ru.md)

<a href="https://rojson.org"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/logo.svg" alt="ROJSON" width="420"></a>

**ROJSON speichert und überträgt Daten in `.rojson`-Dateien. Jeder Feldname wird nur einmal geschrieben, und du öffnest nur die Felder, die du brauchst.**

Für PHP und Laravel, Python, Node.js und weitere Sprachen.

[Website](https://rojson.org) | [Erste Schritte](https://rojson.org/quickstart) | [Format](https://rojson.org/format) | [Beispiele](https://rojson.org/examples) | [Performance](https://rojson.org/performance)

Die Dokumentation ist auf Englisch.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-light.svg" alt="Dieselben fünf Datensätze belegen 265 Byte in JSON, das jeden Feldnamen wiederholt, und 120 Byte in ROJSON, das jeden Namen nur einmal schreibt" width="760">
</picture>

## Dieselben Daten, weniger Platz

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/de-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/de-light.svg" alt="30.000 Bestellungen mit verschachtelten Daten: JSON 8,30 MB, MessagePack 6,55 MB, JSON + zlib 1,20 MB, Parquet + zstd 0,86 MB, ROJSON 0,49 MB" width="680">
</picture>

Die Seite [Performance](https://rojson.org/performance) zeigt die Zeiten und den Vergleich mit anderen Formaten. Mit den Programmen in [rojson-benchmarks](https://github.com/rojson-org/rojson-benchmarks) lassen sich diese Messungen wiederholen.

## Installieren und verwenden

Jeder Name öffnet die Anleitung für die jeweilige Sprache.

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-laravel.de.svg" alt="PHP und Laravel" height="30"></a>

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

<a href="https://rojson.org/javascript"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/nodejs.de.svg" alt="Node.js und JavaScript" height="30"></a>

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

## Weitere Sprachen

<a href="https://rojson.org/java"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/java.de.svg" alt="Java und Kotlin" height="30"></a>

```kotlin
implementation("org.rojson:rojson:0.5.0")
```

<a href="https://rojson.org/dotnet"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dotnet.svg" alt=".NET" height="30"></a>

```sh
dotnet add package Rojson
```

<details>
<summary><b>Go, Ruby, Dart, Swift, C, C++, Rust und die PHP-Erweiterung</b></summary>
<br>

<a href="https://rojson.org/go"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/go.svg" alt="Go" height="30"></a>

```sh
go get github.com/rojson-org/rojson-go
```

<a href="https://rojson.org/ruby"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/ruby.svg" alt="Ruby" height="30"></a>

```sh
bundle add rojson
```

<a href="https://rojson.org/dart"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dart.de.svg" alt="Dart und Flutter" height="30"></a>

```sh
dart pub add rojson
```

<a href="https://rojson.org/swift"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/swift.svg" alt="Swift" height="30"></a>

```swift
.package(url: "https://github.com/rojson-org/rojson-swift", from: "0.5.0")
```

<a href="https://rojson.org/cpp"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/cpp.de.svg" alt="C und C++" height="30"></a>

```sh
conan install --requires=rojson/0.5.0
```

<a href="https://rojson.org/languages"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/rust.svg" alt="Rust" height="30"></a>

```sh
cargo add rojson
```

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-extension.de.svg" alt="PHP, native Erweiterung" height="30"></a>

```sh
pie install rojson/extension
```

</details>

## Vor dem Einsatz

- ROJSON hat die Version 0.5. Bis zur Version 1.0 lässt sich eine Datei nur mit derselben 0.x-Reihe öffnen, die sie geschrieben hat.
- Für Dateien, die Menschen von Hand lesen oder bearbeiten, ist JSON die bessere Wahl. Eine ROJSON-Datei braucht zum Lesen ein Werkzeug.

## Mitmachen

- Stelle Fragen und melde Probleme im [Haupt-Repository](https://github.com/rojson-org/rojson/issues).
- Wenn du eine Bibliothek für eine andere Sprache schreiben willst, beginne mit der [Spezifikation](https://rojson.org/format) und dem [Testkit](https://rojson.org/conformance.json).
- Wenn du das Logo verwenden willst, sieh dir die [Markenseite](https://rojson.org/brand) an.

## ☕ Hilf, den Kaffeevorrat aufzufüllen

ROJSON ist kostenlos, entsteht aber mit viel Kaffee. Wenn es dir ein paar Bytes gespart hat, kannst du dem Entwickler Nachschub spendieren.

Es gibt weder einen ROJSON-Coin noch einen Token. Nur Kaffee.

**Bitcoin** (Bitcoin-Netzwerk)

```
bc1qpnp7jysrfzt6j99fap3vrnxul5vxekpfem5622
```

**Ethereum** (Ethereum-Netzwerk) und **BNB** (BNB Smart Chain)

```
0xe5BF3EA715c946530b01451fe2AbbeC5dFC5F0C4
```

Bitte prüfe vor dem Senden das Netzwerk, denn Transaktionen lassen sich nicht rückgängig machen. Danke!
