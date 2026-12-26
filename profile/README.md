## Object storage for your own servers

**[noglobe](https://github.com/noglobeio/noglobe)** is open-source, S3-compatible object
storage, written in Rust. One program holds the storage engine, the replicated metadata, the
S3 API and a web console. It runs on one server or on a cluster of three to seven, and is an
alternative to MinIO.

[Website](https://noglobe.io) ·
[Quick start](https://noglobe.io/docs/quick-start.html) ·
[Documentation](https://noglobe.io/docs/) ·
[Benchmarks](https://noglobe.io/docs/performance.html) ·
[Docker image](https://hub.docker.com/r/noglobe/noglobe)

```sh
curl -fsSL https://noglobe.io/install.sh | sudo sh
sudo -u noglobe noglobe setup --disk /var/lib/noglobe/disk1
sudo systemctl enable --now noglobed      # http://localhost:9000
```

### Repositories

| | |
|---|---|
| [noglobe](https://github.com/noglobeio/noglobe) | server, console, command line, documentation; issues for everything |
| [noglobe-js](https://github.com/noglobeio/noglobe-js) | library for JavaScript and TypeScript: files, links that end, administration |
| [noglobe-python](https://github.com/noglobeio/noglobe-python) | … for Python |
| [noglobe-go](https://github.com/noglobeio/noglobe-go) | … for Go |
| [noglobe-rust](https://github.com/noglobeio/noglobe-rust) | … for Rust |
| [noglobe-java](https://github.com/noglobeio/noglobe-java) | … for Java and Kotlin |
| [noglobe-csharp](https://github.com/noglobeio/noglobe-csharp) | … for C# |
| [noglobe-php](https://github.com/noglobeio/noglobe-php) | … for PHP |
| [noglobe-ruby](https://github.com/noglobeio/noglobe-ruby) | … for Ruby |
| [noglobe-swift](https://github.com/noglobeio/noglobe-swift) | … for Swift |

Any S3 tool or SDK works too. The server is under the
[AGPL-3.0 or a commercial licence](https://github.com/noglobeio/noglobe/blob/main/LICENSING.md),
the libraries are under Apache-2.0.
