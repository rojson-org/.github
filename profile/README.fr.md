[English](https://github.com/rojson-org) | [Português](https://github.com/rojson-org/.github/blob/main/profile/README.pt.md) | [Español](https://github.com/rojson-org/.github/blob/main/profile/README.es.md) | **Français** | [简体中文](https://github.com/rojson-org/.github/blob/main/profile/README.zh-CN.md) | [日本語](https://github.com/rojson-org/.github/blob/main/profile/README.ja.md) | [Deutsch](https://github.com/rojson-org/.github/blob/main/profile/README.de.md) | [Русский](https://github.com/rojson-org/.github/blob/main/profile/README.ru.md)

<a href="https://rojson.org"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/logo.svg" alt="ROJSON" width="420"></a>

**ROJSON stocke et transporte des données dans des fichiers `.rojson`. Chaque nom de champ est écrit une seule fois, et vous pouvez n'ouvrir que les champs dont vous avez besoin.**

Pour PHP et Laravel, Python, Node.js et d'autres langages.

[Site web](https://rojson.org) | [Prise en main](https://rojson.org/quickstart) | [Format](https://rojson.org/format) | [Exemples](https://rojson.org/examples) | [Performances](https://rojson.org/performance)

La documentation est en anglais.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-light.svg" alt="Les cinq mêmes enregistrements occupent 265 octets en JSON, qui répète le nom de chaque champ, et 120 octets en ROJSON, qui écrit chaque nom une seule fois" width="760">
</picture>

## Les mêmes données, en moins de place

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/fr-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/fr-light.svg" alt="30 000 commandes avec données imbriquées: JSON 8,30 Mo, MessagePack 6,55 Mo, JSON + zlib 1,20 Mo, Parquet + zstd 0,86 Mo, ROJSON 0,49 Mo" width="680">
</picture>

La page [Performances](https://rojson.org/performance) donne les temps et la comparaison avec d'autres formats. Les programmes du dossier [rojson-benchmarks](https://github.com/rojson-org/rojson-benchmarks) permettent de refaire ces mesures.

## Installer et utiliser

Chaque nom ouvre le guide du langage.

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-laravel.fr.svg" alt="PHP et Laravel" height="30"></a>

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

<a href="https://rojson.org/javascript"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/nodejs.fr.svg" alt="Node.js et JavaScript" height="30"></a>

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

## Autres langages

<a href="https://rojson.org/java"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/java.fr.svg" alt="Java et Kotlin" height="30"></a>

```kotlin
implementation("org.rojson:rojson:0.5.0")
```

<a href="https://rojson.org/dotnet"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dotnet.svg" alt=".NET" height="30"></a>

```sh
dotnet add package Rojson
```

<details>
<summary><b>Go, Ruby, Dart, Swift, C, C++, Rust et l'extension PHP</b></summary>
<br>

<a href="https://rojson.org/go"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/go.svg" alt="Go" height="30"></a>

```sh
go get github.com/rojson-org/rojson-go
```

<a href="https://rojson.org/ruby"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/ruby.svg" alt="Ruby" height="30"></a>

```sh
bundle add rojson
```

<a href="https://rojson.org/dart"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dart.fr.svg" alt="Dart et Flutter" height="30"></a>

```sh
dart pub add rojson
```

<a href="https://rojson.org/swift"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/swift.svg" alt="Swift" height="30"></a>

```swift
.package(url: "https://github.com/rojson-org/rojson-swift", from: "0.5.0")
```

<a href="https://rojson.org/cpp"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/cpp.fr.svg" alt="C et C++" height="30"></a>

```sh
conan install --requires=rojson/0.5.0
```

<a href="https://rojson.org/languages"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/rust.svg" alt="Rust" height="30"></a>

```sh
cargo add rojson
```

<a href="https://rojson.org/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-extension.fr.svg" alt="PHP, extension native" height="30"></a>

```sh
pie install rojson/extension
```

</details>

## Avant de l'utiliser

- ROJSON en est à la version 0.5. Jusqu'à la version 1.0, un fichier ne s'ouvre qu'avec la série 0.x qui l'a écrit.
- Pour les fichiers lus ou modifiés à la main, JSON reste le meilleur choix. Il faut un outil pour lire un fichier ROJSON.

## Participer

- Posez vos questions et signalez les problèmes dans le [dépôt principal](https://github.com/rojson-org/rojson/issues).
- Pour écrire une bibliothèque dans un autre langage, commencez par la [spécification](https://rojson.org/format) et le [kit de tests](https://rojson.org/conformance.json).
- Pour utiliser le logo, consultez la [page de la marque](https://rojson.org/brand).

## ☕ Aidez à refaire le stock de café

ROJSON est gratuit, mais son développement carbure au café. S'il vous a fait gagner quelques octets, vous pouvez aider le développeur à ne pas en manquer.

ROJSON n'a ni monnaie ni jeton. Juste du café.

**Bitcoin** (réseau Bitcoin)

```
bc1qpnp7jysrfzt6j99fap3vrnxul5vxekpfem5622
```

**Ethereum** (réseau Ethereum) et **BNB** (BNB Smart Chain)

```
0xe5BF3EA715c946530b01451fe2AbbeC5dFC5F0C4
```

Vérifiez le réseau avant l'envoi, car un transfert ne peut pas être annulé. Merci !
