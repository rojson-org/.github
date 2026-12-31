[English](https://github.com/rojson-org) | [Português](https://github.com/rojson-org/.github/blob/main/profile/README.pt.md) | **Español** | [Français](https://github.com/rojson-org/.github/blob/main/profile/README.fr.md) | [简体中文](https://github.com/rojson-org/.github/blob/main/profile/README.zh-CN.md) | [日本語](https://github.com/rojson-org/.github/blob/main/profile/README.ja.md) | [Deutsch](https://github.com/rojson-org/.github/blob/main/profile/README.de.md) | [Русский](https://github.com/rojson-org/.github/blob/main/profile/README.ru.md)

<a href="https://rojson.org"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/logo.svg" alt="ROJSON" width="420"></a>

**ROJSON guarda y transporta datos en archivos `.rojson`. Cada nombre de campo se escribe una sola vez y puedes abrir solo los campos que necesitas.**

Para PHP y Laravel, Python, Node.js y otros lenguajes.

[Sitio web](https://rojson.org) | [Primeros pasos](https://rojson.org/quickstart) | [Formato](https://rojson.org/format) | [Ejemplos](https://rojson.org/examples) | [Rendimiento](https://rojson.org/performance)

La documentación está en inglés.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-light.svg" alt="Los mismos cinco registros ocupan 265 bytes en JSON, que repite el nombre de cada campo, y 120 bytes en ROJSON, que escribe cada nombre una sola vez" width="760">
</picture>

## Los mismos datos en menos espacio

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/es-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/es-light.svg" alt="30 000 pedidos con datos anidados: JSON 8,30 MB, MessagePack 6,55 MB, JSON + zlib 1,20 MB, Parquet + zstd 0,86 MB, ROJSON 0,49 MB" width="680">
</picture>

La página de [rendimiento](https://rojson.org/performance) muestra los tiempos y la comparación con otros formatos. Los programas de [rojson-benchmarks](https://github.com/rojson-org/rojson-benchmarks) permiten repetir estas mediciones.

## Instalar y usar

Cada nombre abre la guía de ese lenguaje.

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-laravel.es.svg" alt="PHP y Laravel" height="30"></a>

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

<a href="https://rojson.org/javascript"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/nodejs.es.svg" alt="Node.js y JavaScript" height="30"></a>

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

## Otros lenguajes

<a href="https://rojson.org/java"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/java.es.svg" alt="Java y Kotlin" height="30"></a>

```kotlin
implementation("org.rojson:rojson:0.5.0")
```

<a href="https://rojson.org/dotnet"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dotnet.svg" alt=".NET" height="30"></a>

```sh
dotnet add package Rojson
```

<details>
<summary><b>Go, Ruby, Dart, Swift, C, C++, Rust y la extensión de PHP</b></summary>
<br>

<a href="https://rojson.org/go"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/go.svg" alt="Go" height="30"></a>

```sh
go get github.com/rojson-org/rojson-go
```

<a href="https://rojson.org/ruby"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/ruby.svg" alt="Ruby" height="30"></a>

```sh
bundle add rojson
```

<a href="https://rojson.org/dart"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dart.es.svg" alt="Dart y Flutter" height="30"></a>

```sh
dart pub add rojson
```

<a href="https://rojson.org/swift"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/swift.svg" alt="Swift" height="30"></a>

```swift
.package(url: "https://github.com/rojson-org/rojson-swift", from: "0.5.0")
```

<a href="https://rojson.org/cpp"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/cpp.es.svg" alt="C y C++" height="30"></a>

```sh
conan install --requires=rojson/0.5.0
```

<a href="https://rojson.org/languages"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/rust.svg" alt="Rust" height="30"></a>

```sh
cargo add rojson
```

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-extension.es.svg" alt="PHP, extensión nativa" height="30"></a>

```sh
pie install rojson/extension
```

</details>

## Antes de usarlo

- ROJSON está en la versión 0.5. Hasta la versión 1.0, un archivo solo se abre con la misma serie 0.x que lo escribió.
- Para archivos que alguien lee o edita a mano, JSON es la mejor opción. Un archivo ROJSON necesita una herramienta para leerse.

## Participa

- Haz preguntas e informa de problemas en el [repositorio principal](https://github.com/rojson-org/rojson/issues).
- Para crear una biblioteca en otro lenguaje, empieza por la [especificación](https://rojson.org/format) y el [kit de pruebas](https://rojson.org/conformance.json).
- Para usar el logotipo, consulta la [página de la marca](https://rojson.org/brand).

## ☕ Ayuda a reponer el café

ROJSON es gratuito, pero se escribe con mucho café. Si te ahorró algunos bytes, puedes ayudar a que al desarrollador no se le acabe.

ROJSON no tiene moneda ni token. Solo café.

**Bitcoin** (red Bitcoin)

```
bc1qpnp7jysrfzt6j99fap3vrnxul5vxekpfem5622
```

**Ethereum** (red Ethereum) y **BNB** (BNB Smart Chain)

```
0xe5BF3EA715c946530b01451fe2AbbeC5dFC5F0C4
```

Comprueba la red antes de enviar, porque las transferencias no se pueden deshacer. ¡Gracias!
