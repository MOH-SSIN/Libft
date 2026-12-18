# Libft

*This project has been created as part of the 42 curriculum by mez-zahi.*

## Description

Libft is a static C library that re-implements a set of standard libc functions and adds several utility functions for string handling, memory manipulation, output and linked lists. It is the first project of the 42 curriculum and is meant to be reused as a personal toolbox in later projects.

The library is built as `libft.a` and follows these constraints:

- Written in C, compiled with `cc -Wall -Wextra -Werror`
- Compliant with the 42 Norm
- No global variables
- Only `malloc`, `free` and `write` are used from the standard library

## Instructions

### Build

```sh
make          # builds libft.a (mandatory part)
make bonus    # adds the linked list functions to libft.a
make clean    # removes object files
make fclean   # removes object files and libft.a
make re       # fclean + all
```

### Use in a project

Include the header and link against the library:

```c
#include "libft.h"
```

```sh
cc -Wall -Wextra -Werror main.c -L. -lft -o program
```

## Functions

### Part 1: libc functions

| Category   | Functions |
| ---------- | --------- |
| Character  | `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower` |
| String     | `ft_strlen`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strlcpy`, `ft_strlcat`, `ft_strdup`, `ft_atoi` |
| Memory     | `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc` |

### Part 2: additional functions

| Function        | Description |
| --------------- | ----------- |
| `ft_substr`     | Returns a substring of a string |
| `ft_strjoin`    | Concatenates two strings into a new one |
| `ft_strtrim`    | Removes a set of characters from both ends of a string |
| `ft_split`      | Splits a string into an array of strings using a delimiter |
| `ft_itoa`       | Converts an integer to a string |
| `ft_strmapi`    | Applies a function to each character and returns the new string |
| `ft_striteri`   | Applies a function to each character of a string in place |
| `ft_putchar_fd` | Writes a character to a file descriptor |
| `ft_putstr_fd`  | Writes a string to a file descriptor |
| `ft_putendl_fd` | Writes a string followed by a newline to a file descriptor |
| `ft_putnbr_fd`  | Writes an integer to a file descriptor |

### Bonus: linked lists

The bonus functions operate on the following structure:

```c
typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;
```

| Function          | Description |
| ----------------- | ----------- |
| `ft_lstnew`       | Creates a new node |
| `ft_lstadd_front` | Adds a node at the beginning of the list |
| `ft_lstadd_back`  | Adds a node at the end of the list |
| `ft_lstsize`      | Counts the nodes in the list |
| `ft_lstlast`      | Returns the last node |
| `ft_lstdelone`    | Frees one node using a delete function |
| `ft_lstclear`     | Frees a node and all the nodes after it |
| `ft_lstiter`      | Applies a function to the content of each node |
| `ft_lstmap`       | Creates a new list by applying a function to each node |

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

Output:

```
hello
from
libft
```

## Project structure

```
.
├── Makefile
├── libft.h
├── ft_*.c            # one source file per function
└── ft_lst*_bonus.c   # linked list functions (bonus)
```

## Resources

- [Linux manual pages](https://man7.org/linux/man-pages/) for the behavior of each libc function
- [The C Programming Language](https://en.wikipedia.org/wiki/The_C_Programming_Language), Kernighan and Ritchie
- [42 Norm](https://github.com/42School/norminette)
