# Homebrew tap for boidfetch

Terminal boids simulation with system info, written in Go.
Source: https://github.com/aeron-cap/boidfetch

## Install

```bash
brew tap aeron-cap/tap
brew install boidfetch
```

Prebuilt binaries from GitHub Releases (macOS/Linux, amd64/arm64).
The formula in `Formula/boidfetch.rb` is maintained manually per release
until GoReleaser's `brews:` block is configured.

Note: boidfetch's system-info panel is Linux-specific; on macOS some
lines may show `unknown`.
