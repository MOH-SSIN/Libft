<div align="center">

# Libft

**A custom C library re-implementing the standard libc, with string, memory, output and linked list utilities.**

![Language](https://img.shields.io/badge/language-C-00599C?style=flat-square&logo=c&logoColor=white)
![School](https://img.shields.io/badge/42-1337-000000?style=flat-square)
![Type](https://img.shields.io/badge/type-static%20library-4c1?style=flat-square)
![Functions](https://img.shields.io/badge/functions-43-blue?style=flat-square)
![Flags](https://img.shields.io/badge/flags-Wall%20Wextra%20Werror-orange?style=flat-square)

[Overview](#overview) ·
[Getting started](#getting-started) ·
[Functions](#functions) ·
[Example](#example) ·
[Structure](#project-structure)

</div>

---

## Overview

Libft is the first project of the 42 curriculum. The goal is to rebuild a set of everyday C functions from scratch and package them into a single static library, `libft.a`, that can be reused in every later project.

| | |
| --- | --- |
| **Language** | C |
| **Output** | `libft.a` |
| **Compiler flags** | `-Wall -Wextra -Werror` |
| **Allowed from libc** | `malloc`, `free`, `write` |
| **Global variables** | None |
| **Style** | 42 Norm |

### Build pipeline

```mermaid
flowchart LR
    A["ft_*.c"] --> B["ft_*.o"] --> D(["libft.a"])
    C["ft_lst*_bonus.c"] --> E["ft_lst*_bonus.o"] -.->|make bonus| D
```

---

## Getting started

### Build

```sh
git clone https://github.com/MOH-SSIN/Libft.git
cd Libft
make
```

### Makefile rules

| Rule | Description |
| --- | --- |
| `make` | Compiles the mandatory part into `libft.a` |
| `make bonus` | Adds the linked list functions to `libft.a` |
| `make clean` | Removes the object files |
| `make fclean` | Removes the object files and `libft.a` |
| `make re` | Rebuilds the library from scratch |

### Use it in your project

```c
#include "libft.h"
```

```sh
cc -Wall -Wextra -Werror main.c -L. -lft -o program
```

---

## Functions

The library is split into three parts. Click a section to expand it.

<details open>
<summary><b>Part 1 — libc functions</b> (23)</summary>

<br>

| Category | Functions |
| --- | --- |
| Character | `ft_isalpha` `ft_isdigit` `ft_isalnum` `ft_isascii` `ft_isprint` `ft_toupper` `ft_tolower` |
| String | `ft_strlen` `ft_strchr` `ft_strrchr` `ft_strncmp` `ft_strnstr` `ft_strlcpy` `ft_strlcat` `ft_strdup` `ft_atoi` |
| Memory | `ft_memset` `ft_bzero` `ft_memcpy` `ft_memmove` `ft_memchr` `ft_memcmp` `ft_calloc` |

</details>

<details open>
<summary><b>Part 2 — Additional functions</b> (11)</summary>

<br>

| Function | Description |
| --- | --- |
| `ft_substr` | Returns a substring of a string |
| `ft_strjoin` | Concatenates two strings into a new one |
| `ft_strtrim` | Removes a set of characters from both ends of a string |
| `ft_split` | Splits a string into an array of strings using a delimiter |
| `ft_itoa` | Converts an integer to a string |
| `ft_strmapi` | Applies a function to each character and returns a new string |
| `ft_striteri` | Applies a function to each character of a string in place |
| `ft_putchar_fd` | Writes a character to a file descriptor |
| `ft_putstr_fd` | Writes a string to a file descriptor |
| `ft_putendl_fd` | Writes a string followed by a newline to a file descriptor |
| `ft_putnbr_fd` | Writes an integer to a file descriptor |

</details>

<details open>
<summary><b>Bonus — Linked lists</b> (9)</summary>

<br>

```c
typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;
```

```
 head
  │
  ▼
┌─────────┬──────┐   ┌─────────┬──────┐   ┌─────────┬──────┐
│ content │ next ├──►│ content │ next ├──►│ content │ NULL │
└─────────┴──────┘   └─────────┴──────┘   └─────────┴──────┘
```

| Function | Description |
| --- | --- |
| `ft_lstnew` | Creates a new node |
| `ft_lstadd_front` | Adds a node at the beginning of the list |
| `ft_lstadd_back` | Adds a node at the end of the list |
| `ft_lstsize` | Counts the nodes in the list |
| `ft_lstlast` | Returns the last node |
| `ft_lstdelone` | Frees one node using a delete function |
| `ft_lstclear` | Frees a node and all the nodes after it |
| `ft_lstiter` | Applies a function to the content of each node |
| `ft_lstmap` | Creates a new list by applying a function to each node |

</details>

---

## Example

```c
#include "libft.h"

int	main(void)
{
	char	**words;
	int		i;

	words = ft_split("hello from libft", ' ');
	if (!words)
		return (1);
	i = 0;
	while (words[i])
	{
		ft_putendl_fd(words[i], 1);
		free(words[i]);
		i++;
	}
	free(words);
	return (0);
}
```

```sh
$ cc main.c -L. -lft -o demo && ./demo
hello
from
libft
```

---

## Project structure

```
Libft/
├── Makefile
├── libft.h              Prototypes and t_list definition
├── ft_*.c               One source file per function
└── ft_lst*_bonus.c      Linked list functions (bonus)
```

---

## Resources

- [Linux manual pages](https://man7.org/linux/man-pages/) for the reference behavior of each libc function
- [Norminette](https://github.com/42School/norminette), the 42 style checker

---

<div align="center">

Made by [**MOH-SSIN**](https://github.com/MOH-SSIN) · 1337 / 42 Network

</div>
