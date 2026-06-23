[На русском 🇷🇺](README_RUS.md)

# Simple Bash Utils

`s21_cat` and `s21_grep` reproduce the core behavior of the standard Unix tools in C.

**Built:** April 26–May 13, 2024.

The project solves a practical systems-programming task: parse real command-line options, process multiple files and match the output of native utilities on Linux and macOS.

## Implementation highlights

- `cat` supports `-b`, `-e`, `-n`, `-s`, `-t`, `-v` and GNU long options.
- `grep` supports `-e`, `-i`, `-v`, `-c`, `-l`, `-n`, `-h`, `-s`, `-f` and `-o`.
- `getopt_long` handles CLI parsing.
- Flags are stored as bit masks in `cat` and bit fields in `grep`.
- `grep` uses POSIX regex and keeps multiple compiled patterns in a dynamic list.
- Both tools share one error-reporting module.
- Shell tests compare the results with system `cat` and `grep`.

## Build and test

```bash
make -C cat
make -C grep

./cat/s21_cat -n README.md
./grep/s21_grep -in "error" common/*.c

make -C cat test
make -C grep test
```

## License

Apache License 2.0. See [LICENSE](LICENSE).
