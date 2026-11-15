<div align="center">

<h1>Astrotop</h1>

<p><strong>A system monitor that forecasts load as well as reporting it.</strong></p>

<p>
  <img alt="Rust: stable" src="https://img.shields.io/badge/Rust-stable-000000?style=flat-square&logo=rust&logoColor=white">
  <a href="LICENSE"><img alt="license: Apache 2.0" src="https://img.shields.io/badge/license-Apache%202.0-D22128?style=flat-square&logo=apache&logoColor=white"></a>
  <img alt="status: prototype" src="https://img.shields.io/badge/status-prototype-orange?style=flat-square">
</p>

<p>
  <a href="#why">Why</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#status">Status</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

</div>

Astrotop is a system monitor written in Rust. Tools like `top` and `btop` tell you what your
machine is doing *now*. Astrotop aims to also tell you what it will be doing *in five
minutes*, by forecasting CPU and memory load from recent history.

## Why

Most resource problems are trends, not spikes. Memory creeps up until something swaps; a build
or a backup slowly saturates the CPU. A monitor that shows only the current value leaves you
to spot the trend yourself. Forecasting turns "memory is at 78%" into "memory will hit 95% in
four minutes", which is something you can act on.

## How it works

```mermaid
flowchart LR
    OS[("OS counters<br/>via sysinfo")] --> C["collector<br/>CPU %, memory %,<br/>network in / out"]
    C --> H[("snapshot history")]
    H --> P["predict<br/>forecast CPU and memory"]
    C --> E["analytics<br/>render snapshot + forecast"]
    P --> E
    E --> OUT(["terminal"])
```

| Module | Role | Status |
| --- | --- | --- |
| `backend::collector` | Reads CPU usage, memory usage and cumulative network bytes with the [`sysinfo`](https://crates.io/crates/sysinfo) crate | Working |
| `backend::predict` | Turns a history of snapshots into a forecast | Stub: always returns `0.0` |
| `backend::analytics` | Prints the snapshot and the forecast | Working |

## Usage

Requires a stable Rust toolchain ([rustup](https://rustup.rs)).

```bash
git clone https://github.com/NoamFav/Astrotop.git
cd Astrotop
cargo run --release
```

Today it takes one snapshot, prints it and exits:

```text
[SysDash-Ultra] CPU: 12.2%, MEM: 43.5%, net_in: 6439499776, net_out: 4044904448, future CPU: 0.0%, future MEM: 0.0%
```

`net_in` and `net_out` are total bytes since boot, summed over all interfaces.

## Status

Astrotop is an early prototype. Collection works. Forecasting and the interactive view do
not exist yet, and the output still uses the project's working name, *SysDash-Ultra*.

## Roadmap

1. **Sampling loop.** Take a snapshot every second and keep a rolling window of history.
2. **Rates.** Turn cumulative network counters into bytes per second.
3. **Forecasting.** Start with an exponentially weighted moving average and a linear trend
   (Holt's method), which are cheap, explainable and good at "where is this heading".
4. **Terminal UI.** Live graphs with the forecast drawn ahead of the current value, built
   with [ratatui](https://ratatui.rs).
5. **Alerts.** Warn when a forecast crosses a threshold before the real value does.

## License

Licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for copyright
and attribution notices.
