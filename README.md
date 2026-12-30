# clean-deck

A fast formatting for log processing.

## Why

Built while working on a few side projects; sharing in case it is useful to someone else.

## Features

- Streams large inputs instead of loading them into memory
- No network access required
- Graceful fallback when a feature is unsupported
- Safe by default, never overwrites files silently
- Clear progress output for long runs

## Getting started

```bash
go install github.com//open-line-cli@latest
```

## Usage

```go
$ open-line-cli check ./config
$ open-line-cli check ./config --strict
```

## Roadmap

- Add more examples to the README
- Add a Windows-specific test matrix
- Consider a config file option
- Publish prebuilt binaries

## License

MIT
