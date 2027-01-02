# bdu

bdu is a Blood implementation of `du`-style disk usage reporting. It walks each argument once, collects metadata in parallel, aggregates directory totals from the walk, and writes buffered output.

## Build

```sh
blood build
```

## Usage

```sh
./bdu -k /var
./bdu -sh /var
./bdu -a -d 2 /var
./bdu -d0 /var
./bdu --apparent-size -s .
./bdu --json -a .
```

Supported options include `-a` to include files, `-s` to summarize, `-c` for a grand total, `-d` to limit output depth, `-B` for output units, `-b` or `--apparent-size` for logical byte counts, `-k`, `-m`, and `-g` unit selection, `-h` for binary human-readable sizes, `--si` for decimal human-readable sizes, `-x` to stay on the starting filesystem, `-0` for NUL-terminated records, and `--json` for JSON Lines. Combining `--json` with `-0` emits NUL-separated JSON records.

Default output counts allocated filesystem blocks using the platform's `st_blocks` metadata. `--apparent-size` counts logical file lengths. Hard-linked regular files are counted once per root. Symbolic links are not followed.

The JSON format is one record per line with `path`, `bytes`, `blocks`, `depth`, and `directory` fields. `blocks` uses the selected `-B` unit.

## Benchmark

On macOS 27.0.1 arm64 with Dust 1.2.8 and a 20,000-file fixture, release binaries were run 25 times after warming the filesystem cache. The Python harness used `time.perf_counter`, discarded stdout and stderr, and reports median wall time. bdu summary mode took 38.62 ms, bdu root-only depth mode (`-d0`) took 38.17 ms, bdu all-entry output took 40.54 ms, `/usr/bin/du -sk` took 42.48 ms, Dust root-only mode (`dust -P -b -d 0 -p`) took 27.81 ms, and Dust with enough rows to include the whole tree (`dust -P -b -n 22000 -p`) took 86.52 ms. bdu and `du` both reported 80,000 KiB. Dust prints 21,101 rows in its all-entry configuration, so that timing includes tree formatting. These are warm-cache measurements, not cold-cache results.
