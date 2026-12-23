# GRIDLOCK ’02 FPS

A community fork of [**Bijan Bowen’s GRIDLOCK ’02**](https://github.com/OminousIndustries/gridlock-02) for Apple Silicon Macs. Walk through Midtown in first person, take the Civic down 46th Street or explore the shops around Hell’s Kitchen.

![Midtown in the first-person Metal build](macos-fps/docs/first-person.jpg)

## Play on your Mac

Use an Apple Silicon Mac with macOS 13 or later and Apple’s Command Line Tools. Install the tools with `xcode-select --install` if needed.

```sh
git clone https://github.com/freapsy/gridlock-02.git
cd gridlock-02/macos-fps
make -j3 app
open "build/GRIDLOCK '02 FPS.app"
```

[Controls, screenshots and tests](macos-fps/) · [Credits and permissions](macos-fps/CREDITS.md) · [Contribute](CONTRIBUTING.md)

![A Civic, a record store, the phone and the optional bodycam light](macos-fps/docs/midtown.jpg)

## Help improve this version

We’d love M1 Air performance reports, animation fixes and physics improvements. [Open an issue](https://github.com/freapsy/gridlock-02/issues/new) or send a pull request to **freapsy/gridlock-02** on **main**. If you share a clip on X, include the commit and a link here so others can try your changes.

![A storefront before and after damage](macos-fps/docs/facade.jpg)

## Where the game came from

Bijan Bowen made the original city, vehicles, missions and skating game. The original [single C++ file](gridlock.cpp) remains in the root. The [Mac edition](macos-fps/) integrates community work by donpimponnousacondom-afk and NanoBotAgent with a Metal renderer and first-person gameplay. This is an independent fork.

The four Mac platform files listed in [Credits](macos-fps/CREDITS.md) are MIT-licensed. There is no project-wide open-source license for the combined game. See the [upstream licensing discussion](https://github.com/OminousIndustries/gridlock-02/issues/9).
