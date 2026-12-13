# gpuminer-rplant

A high-performance GPU miner (**CUDA** and **OpenCL**) for the [pool.rplant.xyz](https://pool.rplant.xyz)
algorithms.

**Version 6.0.27**

- **No dev fee — 0%.** The miner mines only to your wallet.
- Needs only a GPU driver — no CUDA toolkit (the CUDA runtime is linked in).
- Overclocking from the command line (NVIDIA, CUDA builds), per card and per coin in a dual.
- The nearest working stratum is picked automatically — you only give the port.

## What's new in 6.0.27

- **progpow_epic** and **cuckatoo_epic** — Epic Cash (EPIC), CUDA and OpenCL. The card mines Epic's ProgPoW and
  Cuckatoo heights and, in a dual, the coin of the next `-a` section on the RandomX heights, with its own
  overclock (see [Several pools and dual mining](#several-pools-and-dual-mining)). `--no-cuckatoo` leaves the
  Cuckatoo heights to the dual coin on cards short of memory.
- **progpowz** — Zano (ZANO), CUDA and OpenCL.
- **mercahash** — Mercatura (MCA), MercaHash V2, CUDA and OpenCL.
- `--gpu-fan`; SRBMiner names of the overclock options (`--gpu-coffset`, `--gpu-cclock`, `--gpu-plimit`,
  `--gpu-id`, ...); `--gpu-reset-oc`, `--gpu-disable-oc`.
- Pools are given in sections: each `-a` starts one, followed by its `-o -u -p` (like SRBMiner).
- `oggpow` and `blake3-an` are no longer in the build.

Earlier in the 6.0 line: nullpow (NULL) in 6.0.25, bc3hash (BitcoinIII) and tenero (Tenero) in 6.0.22, aqm64
(AuronQ) in 6.0.20, faster yespower / power2b on RTX 30/40 in 6.0.17.

## Downloads

Pick the archive for your system and card on the [Releases](../../releases) page:

| Archive | Binary inside | Cards | Driver |
|---|---|---|---|
| `gpuminer-rplant-cuda13-linux-x64`, `gpuminer-rplant-cuda13-win64`, HiveOS `gpuminer_rplant` | `gpuminer-rplant-cuda` | NVIDIA RTX 20xx … RTX 50xx | **R580+** |
| `gpuminer-rplant-cuda12-linux-x64`, `gpuminer-rplant-cuda12-win64`, HiveOS `gpuminer_rplant_cuda12` | `gpuminer-rplant-cuda12` | NVIDIA GTX 10xx … RTX 40xx (Linux: RTX 50xx too, R570+) | Linux R525+, Windows R527+ |
| `gpuminer-rplant-opencl-linux-x64`, `gpuminer-rplant-opencl-win64`, HiveOS `gpuminer_rplant_opencl` | `gpuminer-rplant-opencl` | NVIDIA, AMD, Intel | any driver with an OpenCL ICD |

For NVIDIA take **CUDA 13** unless the card is a GTX 10xx or the driver is older than R580; CUDA 12 lacks
`poseidon2b`. The OpenCL build has fewer algorithms (see [Hardware support](#hardware-support)) and no
overclocking options.

## Quick start

Every archive has ready-to-edit launch scripts for the coins its build mines (`miner-<coin>.sh` for Linux,
`miner-<coin>.bat` for Windows), and the Epic Cash duals `miner-epic-noid` and `miner-epic-zano`. Open one,
put in your wallet, run it. Commented examples in each script show how to pick cards (`-d`) and, in the CUDA
builds, overclock. Or start the miner by hand:

```
gpuminer-rplant-cuda -a <algo> -o <port> -u <WALLET>.<worker>
```

For example, Neoxa:

```
gpuminer-rplant-cuda -a kawpow -o 7069 -u <NEOX_WALLET>.rig1
```

## Pool URL (`-o`)

Several short forms are accepted. A **bare port** uses the geo picker, which connects to the nearest working
stratum region:

```
-o <port>                              # geo — nearest region, plain
-o <port> --tls                        # geo — nearest region, TLS
-o eu.rplant.xyz:<port>                # fixed region, plain
-o eu.rplant.xyz:<port> --tls          # fixed region, TLS
-o stratum+tcp://eu.rplant.xyz:<port>  # explicit, plain
-o stratum+tcps://eu.rplant.xyz:<port> # explicit, TLS
```

Regions: `eu` (France), `asia` (Singapore), `na` (Canada). `--noauto` keeps the host you gave.

## Several pools and dual mining

Each `-a` starts a pool section; the `-o -u -p` after it belong to that algorithm. Several `-o` in one section
are backups of each other.

**Epic Cash dual.** Epic's blocks rotate between RandomX, ProgPoW and Cuckatoo. When the first section is
`progpow_epic`, the card mines Epic's ProgPoW and Cuckatoo heights, and every following section with another
algorithm is the dual coin, mined on the RandomX heights without a restart:

```
gpuminer-rplant-cuda -a progpow_epic -o 7050 -u <EPIC_ADDRESS> -a kawpow -o 7069 -u <NEOX_WALLET>
```

- Without a second section the card waits through the RandomX heights.
- Both DAGs and the Cuckatoo solver have to fit in the card's memory; if they do not, the miner says so and
  mines Epic alone. `--no-cuckatoo` gives the Cuckatoo heights to the dual coin as well and saves that memory.
- Overclock keys belong to the section they stand in (Epic before the second `-a`, the dual coin after it), or
  to the point their suffix names: `--gpu-core-offset0` (Epic), `--gpu-core-offset1` (dual).

## GPU selection (`-d`)

- `-d 0,2,4-6` — mine on the listed devices (`--gpu-id` is the same); omitted — all detected GPUs, in PCI bus
  order.
- `-l` — list the detected GPUs and exit.

## Overclocking (CUDA builds)

```
gpuminer-rplant-cuda -a kawpow -o 7069 -u <WALLET> --gpu-core-offset 150 --gpu-mem-offset 1000 --gpu-power-limit 220
```

- `--gpu-core-offset`, `--gpu-mem-offset` (MHz), `--gpu-lock-clock`, `--gpu-mem-clock` (MHz or `max`, `0` takes the
  lock off), `--gpu-power-limit` (W), `--gpu-fan` (%, R520+ driver; the driver's fan curve comes back on exit).
- One value applies to every card, a comma list goes per `-d` device; an empty item leaves that card alone.
- Needs root on Linux and Administrator on Windows.
- SRBMiner's names work too (`--gpu-coffset`, `--gpu-moffset`, `--gpu-cclock`, `--gpu-mclock`, `--gpu-plimit`).
- `--gpu-reset-oc` starts from factory clocks and restores them on exit; `--gpu-disable-oc` ignores every
  `--gpu-*` tuning key.
- `poscan` is memory-bound: do not pin the memory clock low (it costs 3-9x).

## Monitoring (`--api-json`)

```
gpuminer-rplant-cuda -a kawpow -o 7069 -u <WALLET> --api-json 127.0.0.1:4049
```

- `GET /summary` — hashrate, shares and per-card health (clocks, power, temperatures, fan).
- `POST /control` — `{"action":"pause"|"resume"|"shutdown"[,"devices":[0,2]]}`. Off unless `--api-control` is
  given, and authorized by `--api-token=SECRET` as a bearer token.

## Supported coins

The pool's coins this miner mines (`-o` = the pool port):

| Coin | Algo (`-a`) | Port (`-o`) |
|---|---|---|
| Adventurecoin (ADVC) | `yespoweradvc` | 7149 |
| AuronQ (AURQ) | `aqm64` | 7195 |
| Aurora Borealis (ABRS) | `kawpow` | 7184 |
| BitcoinIII (BC3) | `bc3hash` | 7157 |
| Cryptix (CPAY) | `cryptixhash2` | 7153 |
| Epic Cash (EPIC) | `progpow_epic` (dual, see above) | 7050 |
| FearDC (FDCX) | `fdcxhash` | 7074 |
| Firo (FIRO) | `firopow` | 7045 |
| Gaelium (GAEL) | `kawpow` | 7167 |
| Kerrigan (KRGN) | `kawpow` | 7041 |
| Kiirocoin (KIIRO) | `firopow` | 7098 |
| Lumenite (LMT) | `homescrypt` | 7186 |
| LuckyPepe (LPEPE) | `yescryptr32` | 7047 |
| Meowcoin (MEWC) | `meowpow` | 7120 |
| Mercatura (MCA) | `mercahash` | 7072 |
| MicroBitcoin (MBC) | `power2b` | 7022 |
| Miners World Coin (MWC) | `yespowermwc` | 7046 |
| Neoxa (NEOX) | `kawpow` | 7069 |
| Neurai (XNA) | `kawpow` | 7029 |
| NULL (NULL) | `nullpow` | 7073 |
| Numen (NUMN) | `poscan` | 7189 |
| Parano1d (NOID) | `poseidon2b` | 7185 |
| Quantus (QUAN) | `poseidon2gl` | 7188 |
| Ratatoskr (RATR) | `yespower` | 7122 |
| RetroBoomer (TAPE) | `poseidon2b` | 7066 |
| Rhino (RMC) | `yespowerr16` | 7161 |
| SkyDoge (SKY) | `skydoge` | 7091 |
| Telestai (TLS) | `meraki` | 7051 |
| Tidecoin (TDC) | `yespowertide` | 7059 |
| xCoin (XID) | `metaldag` | 7192 |
| Yenten (YTN) | `yespowerr16` | 3382 |
| Zano (ZANO) | `progpowz` | 7064 |

The other algorithms in `--help` are for coins mined elsewhere or not on the pool yet.

## Hardware support

| Algo | Backends | Cards and notes |
|---|---|---|
| `kawpow`, `firopow`, `meraki`, `progpowz`, `emberpow` | CUDA + OpenCL | DAG in card memory |
| `meowpow` | CUDA + OpenCL | DAG over 8 GiB — 8 GiB cards are out |
| `progpow_epic`, `cuckatoo_epic` | CUDA + OpenCL | dual: see above |
| `metaldag` | CUDA + OpenCL | DAG in card memory |
| `fdcxhash` | CUDA + OpenCL | 4.8 GB dataset in card memory |
| `cryptixhash2` | CUDA + OpenCL | |
| `mercahash` | CUDA + OpenCL | 16 MiB of card memory per hash in flight; bound by memory bandwidth |
| `yescryptr16`, `yescryptr32` | CUDA + OpenCL | Windows CUDA: RTX 30xx and newer, R576+ |
| `yespower`, `yespowertide`, `yespoweradvc`, `yespowermwc`, `yespowerr16`, `power2b` | CUDA | RTX 30xx and newer; Windows R576+ |
| `poseidon2b` | CUDA 13 + OpenCL | CUDA: RTX 20xx and newer. OpenCL is for AMD: no OpenCL device multiplies carry-less in hardware, so on NVIDIA it is 4-7 times slower than CUDA |
| `nullpow` | CUDA | RTX 20xx and newer |
| `tenero` | CUDA | RTX 30xx and newer |
| `poseidon2gl`, `bc3hash`, `aqm64`, `poscan`, `homescrypt`, `skydoge` | CUDA | |

yespower needs 96 KiB of shared memory per SM, which Turing (RTX 20xx, GTX 16xx) does not have. On Windows the
yespower and yescrypt kernels want a newer driver than the rest of the binary, and the miner says so at startup
(`GPU DRIVER TOO OLD: R576+ required`).

## Options

```
Usage: gpuminer-rplant-cuda [OPTIONS]

  -a, --algo=ALGO           mining algorithm:
                              kawpow         Ravencoin (RVN), Neoxa (NEOX), Neurai (XNA), HobbyHash (HOBC)
                              firopow        Firo (FIRO)
                              meowpow        Meowcoin (MEWC)
                              meraki         Telestai (TLS)
                              progpow_epic   Epic Cash (EPIC)
                              progpowz       Zano (ZANO)
                              emberpow       Nember (NEMB)
                              cuckatoo_epic  Epic Cash (EPIC)
                              metaldag       xCoin (XID)
                              fdcxhash       FearDC (FDCX)
                              poseidon2b     Parano1d (NOID)
                              poseidon2gl    Quantus (QUAN)
                              cryptixhash2   Cryptix (CPAY)
                              skydoge        SkyDoge (SKY)
                              homescrypt     Lumenite (LMT)
                              bc3hash        BitcoinIII (BC3)
                              mercahash      Mercatura (MCA)
                              poscan         Numen (NUMN)
                              nullpow        NULL (NULL)
                              aqm64          AuronQ (AURQ)
                              tenero         Tenero (TNR)
                              yespowertide   Tidecoin (TDC)
                              yespower       Ratatoskr (RATR)
                              yespoweradvc   Adventurecoin (ADVC)
                              yespowermwc    Miners World Coin (MWC)
                              yespowerr16    Yenten (YTN)
                              power2b        MicroBitcoin (MBC)
                              yescryptr16    GoldCash (GOLD)
                              yescryptr32    LuckyPepe (LPEPE)
  -o, --url=URL             URL of mining server
  -u, --user=USERNAME       wallet address / username for mining server
  -p, --pass=PASSWORD       password for mining server

  -d, --devices=LIST        GPU device indices to mine on, e.g. 0,2,4-6 (default: all detected,
                            in PCI bus order); --gpu-id is the same
  -l, --list-devices        list detected GPU devices (CUDA/OpenCL) and exit
      --gpu-core-offset=LIST  core clock offset in MHz, per -d device (needs root)
      --gpu-mem-offset=LIST   memory clock offset in MHz
      --gpu-lock-clock=LIST   pin the core clock, MHz or 'max'; 0 takes a lock off
      --gpu-mem-clock=LIST    pin the memory clock, MHz or 'max' (needs an R465+ driver); 0 = off
      --gpu-power-limit=LIST  power limit in W
      --gpu-fan=LIST          fan speed in % (R520+ driver), the driver's curve back on exit
                            LIST: one value for every card, or one per -d device; an empty
                            item (or SRB's -9999 / 0 for the power limit / -1 for the fan)
                            leaves that card alone
                            poscan is memory-bound: do not pin the memory clock low
                            (a low --gpu-mem-clock costs it 3-9x); leave it or use 'max'
                            In a dual each key belongs to the -a section it stands in (the
                            main coin before the second -a, the dual coin after it), or to
                            the point its suffix names: --gpu-core-offset0 / --gpu-core-offset1
      SRB names are taken too, with the same suffixes: --gpu-coffset, --gpu-moffset,
      --gpu-cclock, --gpu-mclock, --gpu-plimit, --gpu-fan, --gpu-reset-oc, --gpu-disable-oc;
      --gpu-vddc-offset is accepted and not applied (NVML cannot set a voltage)
      --gpu-reset-oc          factory clocks, power limit and fan curve first, and on exit
      --gpu-disable-oc        ignore every --gpu-* tuning key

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
      --no-cuckatoo         leave Epic cuckatoo heights to the dual pool (cards short of VRAM)
      --user-agent=UA       set a custom user-agent string for the pool
  -V, --version             output version information and exit
```

The OpenCL build lists only its own algorithms and has no `--gpu-*` overclocking keys.

## Notes

- HiveOS: add a custom miner with the URL of the `*hive.tar.gz` archive (`gpuminer_rplant` = CUDA 13,
  `gpuminer_rplant_cuda12`, `gpuminer_rplant_opencl`); algorithm, pool and wallet come from the flight sheet.
- Run several copies on one rig with `-d`, each on its own cards.
