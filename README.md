# Jai Language Support for Visual Studio

TextMate grammar providing syntax highlighting for [Jai programming language](https://x.com/Jonathan_Blow) in Visual Studio 2022+.

Based on [jai-mode.el](https://github.com/valignatev/jai-mode) by Kristoffer Gronlund and Valentin Ignatev.

## Installation

Copy the `Jai` folder into `%userprofile%\.vs\Extensions\`:

```
%userprofile%\.vs\Extensions\Jai\
├── Syntaxes\
│   └── jai.json
└── Snippets\               (optional)
```

Restart Visual Studio if you have any `.jai` files open. Syntax highlighting activates automatically for all `.jai` files.

## Features

- Keywords and control flow (`if`, `for`, `while`, `return`, `defer`, `inline`, etc.)
- Type declarations (`Foo :: struct`, `Bar :: enum`, `Baz :: union`, `T :: #type,`)
- Procedure definitions (`foo :: (x: int)`, `bar : inline ()`)
- Built-in types (`int`, `u64`, `s32`, `float64`, `string`, `bool`, `void`)
- Dollar types (`$T`, `$$`)
- Postfix cast syntax (`value.(Type)`)
- Variable type annotations (`x : int`, `arr : []float64`)
- Dot brace/bracket access (`Type.{}`, `Type.[]`)
- Numeric literals with type suffixes (`123_u64`, `0xFF`, `1e10`)
- Hash directives (`#type`, #import`)
- At-notes (`@Note`)
- Single-quote characters (`'c'`)
- Built-in variables (`it`, `it_index`)
- Block comments (`/* ... */`, nestable)
- Line comments (`// ...`)
- Heredoc strings (`#string TAG ... TAG`)
- Escape sequences in strings

## Mapping from jai-mode.el

| Emacs Face | TextMate Scope |
|---|---|
| `font-lock-keyword-face` | `keyword.control.jai` |
| `font-lock-type-face` | `storage.type.jai` |
| `font-lock-function-name-face` | `entity.name.function.jai` |
| `font-lock-constant-face` | `constant.numeric.jai` |
| `font-lock-variable-name-face` | `variable.language.jai` |
| `font-lock-preprocessor-face` | `keyword.control.directive.jai` |
| `font-lock-string-face` | `string.quoted.double.jai` |
| `comment.block` / `comment.line` | `comment.block.jai` / `comment.line.double-slash.jai` |

## Development

The grammar is a single `jai.json` file placed under `Syntaxes/`. Edit the file and restart Visual Studio to test changes.


## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
