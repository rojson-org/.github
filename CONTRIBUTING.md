# Contributing

## Where to send a change

| Change | Repository |
|---|---|
| Specification, libraries, examples and tests | [rojson](https://github.com/rojson-org/rojson) |
| Website and documentation | [rojson-website](https://github.com/rojson-org/rojson-website) |
| Logo and brand guide | [rojson-brand](https://github.com/rojson-org/rojson-brand) |

`rojson-php`, `rojson-php-ext`, `rojson-go` and `rojson-swift` are copies made from `rojson`. A change made directly in them is lost in the next update, so send it to `rojson`.

## Before you start

For a small fix, open a pull request. For a change in the format or in the functions of a library, open an issue first. Every library must read the files written by the others, so a change in the format affects all of them.

## Pull requests

- Change one thing at a time, and say why it is needed.
- Add a test that fails without the change.
- Run the tests of the library you changed. Its README has the command.
- If you change how files are read or written, also run `python tests/test_rojson.py` in `rojson`. It compares the libraries with each other.
- Write code, names and messages in English.

## License

By sending a change to the code, the specification or the website, you agree to publish it under the MIT license of the project.
