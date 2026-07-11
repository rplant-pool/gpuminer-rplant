# gpuminer-rplant

A high-performance GPU (CUDA) miner for the [pool.rplant.xyz](https://pool.rplant.xyz) pool algorithms.

**Version 6.0.4b — BETA**

Needs only an NVIDIA driver — the CUDA toolkit is **not** required (cudart is linked statically).
Pick the archive matching your OS and GPU on the [Releases](../../releases) page.

## Quick start

```
gpuminer-rplant -a blake3-an -o <port> -u <WALLET>.<worker> -p x -d 0
```

## Pool URL (`-o`)

Several short forms are accepted. A **bare port** uses the geo picker, which automatically
connects to the nearest working stratum region:

```
-o <port>                              # geo — nearest region, plain
-o <port> --tls                        # geo — nearest region, TLS
-o eu.rplant.xyz:<port>                # fixed region, plain
-o eu.rplant.xyz:<port> --tls          # fixed region, TLS
-o stratum+tcp://eu.rplant.xyz:<port>  # explicit, plain
-o stratum+tcps://eu.rplant.xyz:<port> # explicit, TLS
```

Regions: `eu` (France), `asia` (Singapore), `na` (Canada).

## GPU selection (`-d`)

- `-d 0,2,4-6` — mine on the listed CUDA device indices.
- omitted — use all detected GPUs.
- `-l` — list detected GPUs and exit.

## Options

```
Usage: gpuminer-rplant [OPTIONS]

  -a, --algo=ALGO           mining algorithm:
                              blake3-an   alphanumeric (an2) — single BLAKE3 over the 92-byte header
  -o, --url=URL             URL of mining server
  -u, --user=USERNAME       wallet address / username for mining server
  -p, --pass=PASSWORD       password for mining server

  -d, --cuda-devices=LIST   CUDA device indices to mine on, e.g. 0,2,4-6 (default: all detected)
  -l, --list-devices        list detected CUDA devices and exit

  -c, --config=FILE         load a JSON-format configuration file
  -D, --debug               enable debug output
  -h, --help                display this help and exit
  -k, --keepalive           send keepalive to prevent timeout
      --log-file=FILE       log all output to a file
      --noauto              disable geo stratum pick (use the given host only)
  -S, --rsyslog=HOST[:PORT] send log to a remote syslog server over UDP (default port 514)
      --reset-on-stale[=N]  reconnect after N stale shares in a row (default 3)
      --no-color            disable colored output
  -P, --protocol-dump       verbose dump of protocol-level activities
  -x, --proxy=HOST[:PORT]   connect through a SOCKS5 proxy (SOCKS5 only for now)
  -r, --retries=N           number of times to retry before switch to backup server (default: 5)
      --retry-pause=N       time to pause between retries, in seconds (default: 5)
      --time-limit=N        maximum time [s] to mine before exiting the program
      --tls                 enable SSL/TLS support
      --user-agent=UA       set a custom user-agent string for the pool
  -V, --version             output version information and exit
```

## Supported coins

| Coin                 | Algo (-a) | Port (-o) |
|----------------------|-----------|-----------|
| Alphanumeric (ALPHA) | blake3-an | 7176      |

## Notes

- Only an NVIDIA driver is required (no CUDA toolkit). Choose the archive matching your GPU:
  **CUDA 12.8** covers GTX 10xx … RTX 40xx, **CUDA 13** covers RTX 20xx … RTX 50xx (Blackwell).
- Downloads: **Linux** x64, **Windows** x64 (CUDA 12.8 / CUDA 13), and a **HiveOS** custom-miner package.
