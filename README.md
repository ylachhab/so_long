# So Long

A small 2D tile-map game written in C for the 42 Network. Move through
the map, gather the collectibles, and reach the exit. The repository
includes XPM textures and a separate bonus target.

## Build and play

The existing Makefile targets macOS and links against MiniLibX and Apple
graphics frameworks. The current checkout stores `printf/` and `gnl/` as
Git submodule entries without URL mappings, so a clean clone is missing
their sources. Recover the original dependency checkouts and make the
MiniLibX headers and library available to the compiler before using
the following commands.

```sh
make
./so_long maps/map.ber
```

Use the arrow keys or WASD to move and Esc to leave. Try a bonus map
after `make bonus` using `./so_long_bonus maps/map_bonus.ber`.

[`src`](src) owns map loading, input and rendering.
[`maps`](maps) contains examples for the standard and bonus builds.
Map checks keep malformed layouts from reaching the rendering loop.
