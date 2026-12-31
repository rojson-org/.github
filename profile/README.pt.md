[English](https://github.com/rojson-org) | **Português** | [Español](https://github.com/rojson-org/.github/blob/main/profile/README.es.md) | [Français](https://github.com/rojson-org/.github/blob/main/profile/README.fr.md) | [简体中文](https://github.com/rojson-org/.github/blob/main/profile/README.zh-CN.md) | [日本語](https://github.com/rojson-org/.github/blob/main/profile/README.ja.md) | [Deutsch](https://github.com/rojson-org/.github/blob/main/profile/README.de.md) | [Русский](https://github.com/rojson-org/.github/blob/main/profile/README.ru.md)

<a href="https://rojson.org/pt"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/logo.svg" alt="ROJSON" width="420"></a>

**O ROJSON guarda e transporta dados em arquivos `.rojson`. Cada nome de campo é escrito uma vez, e dá para abrir só os campos de que você precisa.**

Para PHP e Laravel, Python, Node.js e outras linguagens.

[Site](https://rojson.org/pt) | [Implementar](https://rojson.org/pt/quickstart) | [Formato](https://rojson.org/pt/format) | [Exemplos](https://rojson.org/pt/examples) | [Desempenho](https://rojson.org/pt/performance)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/columns-light.svg" alt="Os mesmos cinco registros ocupam 265 bytes em JSON, que repete o nome de cada campo, e 120 bytes em ROJSON, que escreve cada nome uma vez" width="760">
</picture>

## Os mesmos dados, em menos espaço

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/pt-dark.svg">
  <img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/sizes/pt-light.svg" alt="30.000 pedidos aninhados: JSON 8,30 MB, MessagePack 6,55 MB, JSON + zlib 1,20 MB, Parquet + zstd 0,86 MB, ROJSON 0,49 MB" width="680">
</picture>

A página [Desempenho](https://rojson.org/pt/performance) traz os tempos e a comparação com outros formatos. Os programas em [rojson-benchmarks](https://github.com/rojson-org/rojson-benchmarks) repetem essas medições.

## Instalar e usar

Cada nome abre o guia da linguagem.

<a href="https://rojson.org/pt/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-laravel.pt.svg" alt="PHP e Laravel" height="30"></a>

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

<a href="https://rojson.org/pt/python"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/python.svg" alt="Python" height="30"></a>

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

<a href="https://rojson.org/pt/javascript"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/nodejs.pt.svg" alt="Node.js e JavaScript" height="30"></a>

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

## Outras linguagens

<a href="https://rojson.org/pt/java"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/java.pt.svg" alt="Java e Kotlin" height="30"></a>

```kotlin
implementation("org.rojson:rojson:0.5.0")
```

<a href="https://rojson.org/pt/dotnet"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dotnet.svg" alt=".NET" height="30"></a>

```sh
dotnet add package Rojson
```

<details>
<summary><b>Go, Ruby, Dart, Swift, C, C++, Rust e a extensão do PHP</b></summary>
<br>

<a href="https://rojson.org/pt/go"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/go.svg" alt="Go" height="30"></a>

```sh
go get github.com/rojson-org/rojson-go
```

<a href="https://rojson.org/pt/ruby"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/ruby.svg" alt="Ruby" height="30"></a>

```sh
bundle add rojson
```

<a href="https://rojson.org/pt/dart"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/dart.pt.svg" alt="Dart e Flutter" height="30"></a>

```sh
dart pub add rojson
```

<a href="https://rojson.org/pt/swift"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/swift.svg" alt="Swift" height="30"></a>

```swift
.package(url: "https://github.com/rojson-org/rojson-swift", from: "0.5.0")
```

<a href="https://rojson.org/pt/cpp"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/cpp.pt.svg" alt="C e C++" height="30"></a>

```sh
conan install --requires=rojson/0.5.0
```

<a href="https://rojson.org/pt/languages"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/rust.svg" alt="Rust" height="30"></a>

```sh
cargo add rojson
```

<a href="https://rojson.org/pt/php"><img src="https://raw.githubusercontent.com/rojson-org/.github/main/profile/images/install/php-extension.pt.svg" alt="PHP, extensão nativa" height="30"></a>

```sh
pie install rojson/extension
```

</details>

## Antes de usar

- O ROJSON está na versão 0.5. Até a versão 1.0, um arquivo só abre na mesma série 0.x em que foi gravado.
- Para arquivos que alguém lê ou edita à mão, o JSON é a melhor escolha. Um arquivo ROJSON precisa de uma ferramenta para ser lido.

## Participe

- Tire dúvidas e relate problemas no [repositório principal](https://github.com/rojson-org/rojson/issues).
- Para criar uma biblioteca em outra linguagem, comece pela [especificação](https://rojson.org/pt/format) e pelo [kit de testes](https://rojson.org/conformance.json).
- Para usar o logotipo, veja a [página da marca](https://rojson.org/pt/brand).

## ☕ Ajude a repor o café

O ROJSON é gratuito, mas é escrito à base de muito café. Se ele economizou alguns bytes para você, ajude o desenvolvedor a manter o estoque.

Não existe moeda nem token do ROJSON. Só café.

**Bitcoin** (rede Bitcoin)

```
bc1qpnp7jysrfzt6j99fap3vrnxul5vxekpfem5622
```

**Ethereum** (rede Ethereum) e **BNB** (BNB Smart Chain)

```
0xe5BF3EA715c946530b01451fe2AbbeC5dFC5F0C4
```

Confira a rede antes de enviar, porque a transferência não pode ser desfeita. Obrigado!
