# xcmdr

The Swift side of [XCommander](https://github.com/XCommanderDev/xcommander.el).

xcmdr is a small command-line tool and server that gives editors what they
need to work on Swift packages and Xcode projects: a description of the
project, its schemes and targets, and in time a build server for
SourceKit-LSP, builds, tests and simulators. It is written in Swift and builds
on what the Swift project already ships, like swift-build and
swift-tools-protocols.

Emacs is the first editor it serves, but nothing in it is tied to Emacs.

## Status

In development, and not ready for use yet. It needs macOS 15 or later and
Xcode.

```sh
swift build
swift test
```

## License

MIT.
