<div align="center">

# ft_printf

**A from-scratch re-implementation of the C `printf` function, built on variadic arguments.**

![Language](https://img.shields.io/badge/language-C-00599C?style=flat-square&logo=c&logoColor=white)
![School](https://img.shields.io/badge/42-1337-000000?style=flat-square)
![Type](https://img.shields.io/badge/type-static%20library-4c1?style=flat-square)
![Conversions](https://img.shields.io/badge/conversions-9-blue?style=flat-square)
![Flags](https://img.shields.io/badge/flags-Wall%20Wextra%20Werror-orange?style=flat-square)

[Overview](#overview) ·
[Getting started](#getting-started) ·
[Conversions](#supported-conversions) ·
[How it works](#how-it-works) ·
[Structure](#project-structure)

</div>

---

## Overview

`ft_printf` recreates the behavior of the standard `printf`. It reads a format string, replaces each conversion specifier with the matching argument, writes the result to standard output and returns the number of characters printed.

The project is a practical introduction to **variadic functions** (`<stdarg.h>`), format parsing and number-base conversion, and it is packaged as a static library, `libftprintf.a`.

| | |
| --- | --- |
| **Language** | C |
| **Output** | `libftprintf.a` |
| **Prototype** | `int ft_printf(const char *format, ...);` |
| **Compiler flags** | `-Wall -Wextra -Werror` |
| **Output function** | `write` |
| **Return value** | Number of characters printed |
| **Style** | 42 Norm |

---

## Getting started

### Build

```sh
git clone https://github.com/MOH-SSIN/ft_printf.git
cd ft_printf
make
```

### Makefile rules

| Rule | Description |
| --- | --- |
| `make` | Compiles the sources into `libftprintf.a` |
| `make clean` | Removes the object files |
| `make fclean` | Removes the object files and `libftprintf.a` |
| `make re` | Rebuilds the library from scratch |

### Use it in your project

```c
#include "ft_printf.h"
```

```sh
cc -Wall -Wextra -Werror main.c -L. -lftprintf -o program
```

---

## Supported conversions

| Specifier | Argument type | Output |
| :---: | --- | --- |
| `%c` | `int` | A single character |
| `%s` | `char *` | A string |
| `%p` | `void *` | A pointer address in hexadecimal, prefixed with `0x` |
| `%d` | `int` | A signed decimal integer |
| `%i` | `int` | A signed decimal integer |
| `%u` | `unsigned int` | An unsigned decimal integer |
| `%x` | `unsigned int` | An unsigned hexadecimal integer, lowercase |
| `%X` | `unsigned int` | An unsigned hexadecimal integer, uppercase |
| `%%` | none | A literal percent sign |

---

## Example

```c
#include "ft_printf.h"

int	main(void)
{
	int	len;
	int	n;

	n = 42;
	len = ft_printf("char: %c | string: %s\n", 'A', "hello");
	ft_printf("decimal: %d | unsigned: %u\n", -n, 3000000000u);
	ft_printf("hex: %x | HEX: %X | pointer: %p\n", 255, 255, &n);
	ft_printf("progress: 100%%\n");
	ft_printf("first line printed %d characters\n", len);
	return (0);
}
```

```sh
$ cc main.c -L. -lftprintf -o demo && ./demo
char: A | string: hello
decimal: -42 | unsigned: 3000000000
hex: ff | HEX: FF | pointer: 0x16fdff2c8
progress: 100%
first line printed 24 characters
```

The pointer address will differ on every run.

---

## How it works

```mermaid
flowchart TD
    A["ft_printf(format, ...)"] --> B{"Next character is %?"}
    B -- no --> C["ft_print_char"]
    B -- yes --> D["ft_format: read the specifier"]
    D --> E["%c"] --> C
    D --> F["%s"] --> G["ft_print_str"]
    D --> H["%d  %i"] --> I["ft_print_int"]
    D --> J["%u"] --> K["ft_print_unsigned"]
    D --> L["%x  %X"] --> M["ft_print_digit"]
    D --> N["%p"] --> O["ft_print_pointer"]
    I --> M
    K --> M
    C --> P["write"]
    G --> P
    M --> P
    O --> P
```

1. `ft_printf` walks through the format string one character at a time.
2. A regular character is written as is. A `%` hands the next character to `ft_format`, which picks the right helper from the specifier.
3. Each helper returns the number of characters it wrote, and `ft_printf` adds them up into the final return value.
4. Numbers are converted with a single recursive function, `ft_print_digit`, which takes the base (10 or 16) and the letter case as parameters.

---

## Project structure

```
ft_printf/
├── Makefile
├── ft_printf.h           Prototypes
├── ft_printf.c           Format parsing and dispatch
├── ft_print_char.c       %c and %%
├── ft_print_str.c        %s
├── ft_print_int.c        %i
├── ft_print_digit.c      Base conversion (decimal, hexadecimal)
├── ft_print_unsigned.c   %u
└── ft_print_pointer.c    %p
```

---

## Resources

- [printf manual page](https://man7.org/linux/man-pages/man3/printf.3.html) for the reference behavior
- [stdarg manual page](https://man7.org/linux/man-pages/man3/stdarg.3.html) for variadic arguments
- [Norminette](https://github.com/42School/norminette), the 42 style checker

---

<div align="center">

Made by [**MOH-SSIN**](https://github.com/MOH-SSIN) · 1337 / 42 Network

</div>
