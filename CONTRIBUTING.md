# Contributing to GRIDLOCK ’02 FPS

Choose one change you can show or measure. A five-second clip of a wheel losing contact or a repeatable walking route is useful even if you have no code yet.

1. Fork [freapsy/gridlock-02](https://github.com/freapsy/gridlock-02) and branch from its current `main`. If GitHub already gave you a fork in this network, create a branch from this fork’s `main`.
2. Work inside `macos-fps/`. Keep Bijan’s original single-file edition intact.
3. Run `make check` and the [Metal tests](macos-fps/README.md#test-and-contribute). For a rendering fix, capture the same camera and light before and after. For a performance fix, include the chip, OS, resolution, sample route and frame times. Say what you could not test.
4. Choose **freapsy/gridlock-02** as the base repository and **main** as the base branch when opening a PR. GitHub may suggest the original project instead.
5. Link the issue, describe what changes for the player, and credit any sources. Share screenshots or a clip on X if you like. Include the commit and a link back so other players can reproduce it.

Keep personal details, saves, real photos, local paths and game builds out of commits. Only contribute code and assets you have permission to share. Include the source and terms for new assets. Please review the [current licensing scope](macos-fps/CREDITS.md) before contributing.

## Good first tests

- On an M1 Air, run the benchmark on power and after ten minutes of play. Watch for heat-related slowdowns.
- Visit Second Deck, return to the street, then ride a bike to Courier Depot. Report a route that gets stuck.
- Compare hand positions in the right-hand-drive Civic and a left-hand-drive sedan while aiming through the window.
- Watch a damaged block reload. Check whether the opening appears before or after you can walk inside.
