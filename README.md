<div align="right">
<a href="https://github.com/kohltastrophe/hyperloglog/releases"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/main/.github/img/link-download-dark.svg"><img alt="Download" src="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/main/.github/img/link-download.svg"></picture></a>
<a href="https://discord.gg/kohl"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/main/.github/img/link-discord-dark.svg"><img alt="Discord" src="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/main/.github/img/link-discord.svg"></picture></a>
</div>

# HyperLogLog

[![CI](https://img.shields.io/github/actions/workflow/status/kohltastrophe/hyperloglog/ci.yml?style=for-the-badge)](https://github.com/kohltastrophe/hyperloglog/actions/workflows/ci.yml) [![Coverage](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/kohltastrophe/hyperloglog/badges/coverage.json&style=for-the-badge)](https://github.com/kohltastrophe/hyperloglog/actions/workflows/ci.yml) [![License](https://img.shields.io/github/license/kohltastrophe/hyperloglog?style=for-the-badge)](LICENSE.md)

A HyperLogLog++ cardinality estimator for Luau. It counts distinct numbers, strings, and buffers using at most 16 KB of register memory at the default precision (`p = 14`, ~0.81% standard error).

- **Low memory:** Starts in a compact sparse `buffer` for small sets and promotes to a fixed `1 + 2^p` byte `buffer` once more than $3m / 16$ registers are set.
- **Accurate across all sizes:** Uses LinearCounting for small sets and HyperLogLog++ bias correction below $5m$ across all precisions ($p \in [4, 18]$).
- **Built-in serialization:** [`serialize`](#hyperloglogserialize) and [`deserialize`](#hyperloglogdeserializedata) pack and validate estimators into a standalone `buffer` for `DataStore` or `MessagingService`.
- **Cross-server merging:** [`merge`](#hyperloglogmergeother), [`clone`](#hyperloglogclone), and [`clear`](#hyperloglogclear) combine, copy, and reset estimators for multi-server and rolling-window metrics.

## Installation

Add `kohltastrophe/hyperloglog` in `wally.toml`:

```toml
[dependencies]
HyperLogLog = "kohltastrophe/hyperloglog@0.1.0"
```

Or install the Wally package with [pesde](https://pesde.dev) for Roblox:

```sh
pesde add wally#kohltastrophe/hyperloglog
```

You can also download `HyperLogLog.rbxm` from [Releases](https://github.com/kohltastrophe/hyperloglog/releases) or vendor the `dist` branch / `src/` directly with Rojo.

## Quick Start

```luau
local HyperLogLog = require(path.to.HyperLogLog)

local serverA = HyperLogLog.new(14)
for userId = 1, 10_000 do
	serverA:add(userId)
end
serverA:add("guest:session-42")

print(serverA:estimate()) --> ~10001

-- Save to a buffer for DataStore or MessagingService
local payload = serverA:serialize()
local restored = HyperLogLog.deserialize(payload)

-- Merge counts from another server without mutating serverA
local serverB = HyperLogLog.new(14)
for userId = 5_001, 15_000 do
	serverB:add(userId)
end

if restored then
	local combined = restored:clone()
	combined:merge(serverB)
	print(combined:estimate()) --> ~15001
end
```

## Precision, Memory & Standard Error

Pass a precision `p` from `4` to `18` to choose your memory and accuracy trade-off ($m = 2^p$ registers). Estimators start in an open-addressed sparse `buffer` (at most `m` bytes) and switch to a fixed `1 + m` byte dense `buffer` once more than $3m / 16$ sparse registers are set.

| Precision (`p`) | Registers (`m = 2^p`) | Dense Memory (`1 + m`) | Standard Error (`1.04 / sqrt(m)`) |
| :--- | :--- | :--- | :--- |
| `10` | `1,024` | `1 KB` (`1,025 B`) | `3.25%` |
| `12` | `4,096` | `4 KB` (`4,097 B`) | `1.63%` |
| `14` *(default)* | `16,384` | `16 KB` (`16,385 B`) | `0.81%` |
| `16` | `65,536` | `64 KB` (`65,537 B`) | `0.41%` |
| `18` | `262,144` | `256 KB` (`262,145 B`) | `0.20%` |

## API Reference

### `HyperLogLog.new(precision?)`

```luau
function HyperLogLog.new(precision: number?): HyperLogLog
```

Creates an empty `HyperLogLog` estimator. `precision` is floored and clamped to `[4, 18]`, defaulting to `14` when omitted or `NaN`.

### `HyperLogLog:add(item)`

```luau
function HyperLogLog:add(item: buffer | number | string): ()
```

Adds a number, string, or buffer to the estimator. Numbers are hashed as little-endian 64-bit floats (`-0` matches `0`, and `NaN` values share one canonical hash). Strings and buffers are hashed by their raw bytes, so `"abc"` and `buffer.fromstring("abc")` count as the same item.

### `HyperLogLog:estimate()`

```luau
function HyperLogLog:estimate(): number
```

Returns the estimated number of distinct items added so far, rounded to the nearest integer.

### `HyperLogLog:merge(other)`

```luau
function HyperLogLog:merge(other: HyperLogLog): ()
```

Merges `other` into `self` in place so `self:estimate()` reflects the union of both estimators. Throws an error if `self` and `other` have different precisions.

### `HyperLogLog:clone()`

```luau
function HyperLogLog:clone(): HyperLogLog
```

Returns an independent copy of the estimator. Mutating the copy doesn't affect `self`.

### `HyperLogLog:clear()`

```luau
function HyperLogLog:clear(): ()
```

Resets the estimator back to empty in place so `self:estimate()` returns `0`.

### `HyperLogLog:serialize()`

```luau
function HyperLogLog:serialize(): buffer
```

Packs the estimator into a standalone `buffer` for storage or network transport. Dense estimators take `1 + 2^p` bytes, and sparse estimators delta-compress their active registers with varints.

### `HyperLogLog.deserialize(data)`

```luau
function HyperLogLog.deserialize(data: buffer): HyperLogLog?
```

Restores a `HyperLogLog` estimator from a buffer created by `HyperLogLog:serialize()`. Dense buffers are copied so the returned estimator never shares memory with `data`. If the buffer is invalid or corrupted, `deserialize` warns and returns `nil`.

## Credits

Thanks to [@XoifailTheGod](https://www.roblox.com/users/558808710) for helping optimize and test the library.

## References

- Heule, Nunkesser, Hall — [*HyperLogLog in Practice: Algorithmic Engineering of a State of The Art Cardinality Estimation Algorithm*](https://research.google.com/pubs/archive/40671.pdf)
- [*HyperLogLog++ Bias Correction Empirical Data*](https://docs.google.com/document/d/1gyjfMHy43U9OWBXxfaeG-3MjGzejW1dlpyMwEYAAWEI/mobilebasic)

## Sponsors

HyperLogLog is free and [MIT-licensed](LICENSE.md). If HyperLogLog is useful to you or your team, you can support its development through [GitHub Sponsors](https://github.com/sponsors/kohltastrophe) or [Ko-fi](https://ko-fi.com/kohltastrophe).

<p align="center">
  <a href="https://github.com/sponsors/kohltastrophe"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/badges/sponsor-github-dark.svg" /><img src="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/badges/sponsor-github-light.svg" alt="GitHub Sponsors" width="390" /></picture></a><a href="https://ko-fi.com/kohltastrophe"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/badges/sponsor-kofi-dark.svg" /><img src="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/badges/sponsor-kofi-light.svg" alt="Ko-fi" width="390" /></picture></a>
</p>

<p align="center">
  <a href="https://kohltastrophe.github.io/kohltastrophe/sponsors.svg"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/badges/sponsors-dark.svg" /><img src="https://raw.githubusercontent.com/kohltastrophe/kohltastrophe/badges/sponsors-light.svg" alt="Sponsors" /></picture></a>
</p>
