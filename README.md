# gpuminer-rplant

A high-performance GPU miner (**CUDA** and **OpenCL**) for the [pool.rplant.xyz](https://pool.rplant.xyz) algorithms.

**Version 6.0.10**

Needs only a GPU driver — the CUDA toolkit is **not** required (cudart is linked statically).
Pick the archive matching your OS and GPU on the [Releases](../../releases) page.

## Quick start

```
gpuminer-rplant-cuda -a blake3-an -o 7176 -u <WALLET>.<worker> -p x
```

## Supported coins

| Coin | Algo (`-a`) | Port (`-o`) |
|---|---|---|
| Alphanumeric (ALPHA) | `blake3-an` | 7176 |
| BitcoinIII (BC3) | `sha3-256t` | 7157 |
| Velkar (VELK) | `velkarhash` | 7178 |
| Neoxa (NEOX) | `kawpow` | 7069 |
| Neurai (XNA) | `kawpow` | 7029 |
| Meowcoin (MEWC) | `meowpow` | 7120 |
| Firo (FIRO) | `firopow` | 7045 |
| Telestai (TLS) | `meraki` | 7051 |
| Oggcoin (OGG) | `oggpow` | 7169 |
| GoldCash (GOLD) | `yescryptr16` | 7048 |
| LuckyPepe (LPEPE) | `yescryptr32` | 7047 |
| Tidecoin (TDC) | `yespowertide` | 7059 |
| Ratatoskr (RATR) | `yespower` | 7122 |
| Adventurecoin (ADVC) | `yespoweradvc` | 7149 |
| Miners World Coin (MWC) | `yespowermwc` | 7046 |
| Yenten (YTN) | `yespowerr16` | 3382 |
| MicroBitcoin (MBC) | `power2b` | 7022 |

## Hardware support

| Algo | Backends | GPU | Driver | VRAM |
|---|---|---|---|---|
| `blake3-an` | CUDA + OpenCL | Pascal+ | R525+ | — |
| `sha3-256t` | CUDA + OpenCL | Pascal+ | R525+ | — |
| `velkarhash` | CUDA + OpenCL | Pascal+ | R525+ | 8 MiB per nonce |
| `kawpow`, `firopow`, `meraki`, `oggpow` | CUDA + OpenCL | Pascal+ | R525+ | DAG, 1…6 GiB |
| `meowpow` | CUDA + OpenCL | Pascal+ | R525+ | DAG 9.5 GiB — 8 GiB cards are out |
| `yescryptr16`, `yescryptr32` | CUDA + OpenCL | Pascal+ (Windows: Ampere+) | R525+ · Windows **R576+** | — |
| `yespower`, `yespowertide`, `yespoweradvc`, `yespowermwc`, `yespowerr16`, `power2b` | CUDA only | **Ampere+** | R525+ · Windows **R576+** | — |

yespower needs 96 KiB of shared memory per SM, which Turing does not have — that one is the
architecture, not the build. On Windows those two families also want a newer driver than the
rest of the binary: their kernels are built with a newer CUDA toolkit, and the miner says so
at startup (`GPU DRIVER TOO OLD: R576+ required`).

| Archive | GPUs | Driver |
|---|---|---|
| `cuda-linux-x64`, `cuda-hive` | GTX 10xx … RTX 50xx | R525+ (RTX 50xx: R570+) |
| `cuda-win64` | GTX 10xx … RTX 40xx | R527+ |
| `cuda13-win64` | RTX 20xx … RTX 50xx | **R580+** |
| `opencl-linux-x64`, `opencl-win64`, `opencl-hive` | NVIDIA and AMD | any driver with an OpenCL ICD |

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

- `-d 0,2,4-6` — mine on the listed device indices.
- omitted — use all detected GPUs.
- `-l` — list detected GPUs and exit.

## Monitoring (`--api-json`)

```
gpuminer-rplant-cuda -a blake3-an -o 7176 -u <WALLET> --api-json 127.0.0.1:4049
```

- `GET /summary` — hashrate, shares and per-device health (clocks, power, temperatures, fan).
- `POST /control` — `{"action":"pause"|"resume"|"shutdown"[,"devices":[0,2]]}`. Off unless
  `--api-control` is given, and authorized by `--api-token=SECRET` as a bearer token.

## Options

```
Usage: gpuminer-rplant [OPTIONS]

  -a, --algo=ALGO           mining algorithm:
                              kawpow         Ravencoin (RVN), Neoxa (NEOX), Neurai (XNA), HobbyHash (HOBC)
                              firopow        Firo (FIRO)
                              meowpow        Meowcoin (MEWC)
                              meraki         Telestai (TLS)
                              oggpow         Oggcoin (OGG)
                              blake3-an      Alphanumeric (AN)
                              velkarhash     Velkar (VELK)
                              sha3-256t      BitcoinIII (BC3)
                              yespowertide   Tidecoin (TDC)
                              yespower       Ratatoskr
                              yespoweradvc   Adventurecoin (ADVC)
                              yespowermwc    Miners World Coin (MWC)
                              yespowerr16    Yenten (YTN)
                              power2b        MicroBitcoin (MBC)
                              yescryptr16    GoldCash (GOLD)
                              yescryptr32    LuckyPepe
  -o, --url=URL             URL of mining server
  -u, --user=USERNAME       wallet address / username for mining server
  -p, --pass=PASSWORD       password for mining server

  -d, --devices=LIST        GPU device indices to mine on, e.g. 0,2,4-6 (default: all detected)
  -l, --list-devices        list detected GPU devices (CUDA/OpenCL) and exit
      --gpu-core-offset=LIST  core clock offset in MHz, per -d device (needs root)
      --gpu-mem-offset=LIST   memory clock offset in MHz
      --gpu-lock-clock=LIST   pin the core clock, MHz or 'max'
      --gpu-mem-clock=LIST    pin the memory clock, MHz or 'max' (needs an R465+ driver)
      --gpu-power-limit=LIST  power limit in W

  -b, --api-bind=ADDR:PORT  raw text API (legacy)
      --api-json=ADDR:PORT  JSON API over HTTP: GET /summary, POST /control
      --api-control         allow POST /control (pause, resume, shutdown)
      --api-token=SECRET    bearer token required by POST /control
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
  -x, --proxy=URL           SOCKS5/HTTP proxy: [socks5://|http://][user[:pass]@]host:port
  -r, --retries=N           number of times to retry before switch to backup server (default: 5)
      --retry-pause=N       time to pause between retries, in seconds (default: 5)
      --time-limit=N        maximum time [s] to mine before exiting the program
      --tls                 enable SSL/TLS support
      --user-agent=UA       set a custom user-agent string for the pool
  -V, --version             output version information and exit
```

## Notes

- Only a GPU driver is required (no CUDA toolkit). For NVIDIA, take **CUDA 12.8** for
  GTX 10xx … RTX 40xx and **CUDA 13** for RTX 20xx … RTX 50xx (Blackwell); for AMD, take OpenCL.
- Downloads: **Linux** x64, **Windows** x64 (CUDA 12.8 / CUDA 13 / OpenCL) and **HiveOS**
  custom-miner packages for CUDA and OpenCL.
