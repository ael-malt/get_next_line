# get_next_line

A function that returns a file one line at a time, each time it is called.

```c
char *get_next_line(int fd);
```

## How it works

- Reads `BUFFER_SIZE` bytes at a time with `read()` and keeps what is left after the newline in a static buffer for the next call.
- Returns the line including its `\n`, or `NULL` at end of file or on error.
- Works with any buffer size, from 1 to very large values.
- **Bonus:** reads several file descriptors at once, with one buffer per fd, so calls on different files can be mixed.

## Usage

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c
# bonus: get_next_line_bonus.c get_next_line_utils_bonus.c
```

```c
int fd = open("file.txt", O_RDONLY);
char *line;
while ((line = get_next_line(fd)))
{
    printf("%s", line);
    free(line);
}
```

---

Part of my [42 Paris](https://42.fr) projects. More about me and my work: **[ael-malt.ovh](https://ael-malt.ovh)**
