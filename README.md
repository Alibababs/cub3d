# cub3D

![Grade: 125 out of 100](https://github.com/user-attachments/assets/16fc31da-e89f-4876-8a80-a4db37003cc7)

A first-person maze explorer written in C with MiniLibX, in the style of Wolfenstein 3D. It draws a 3D view from a 2D map with raycasting.

![A brick room with animated torches and the minimap](docs/screenshot.png)

## Features

- Textured walls, with a different image for each direction
- Doors that open with a key and close behind you
- Minimap with walls, doors and the player
- Rotation with the mouse or the keyboard
- Animated torches
- Wall collisions, with sliding along the walls

## Build and run

The game runs on Linux with X11. MiniLibX is included in the repository.

```bash
# Debian or Ubuntu
sudo apt install build-essential libx11-dev libxext-dev libbsd-dev

git clone https://github.com/Alibababs/cub3d.git
cd cub3d
make
./cub3D maps/subject_with_bonus.cub
```

Start the game from the project folder, because it loads the images from `textures/`. More maps are in `maps/valid/`, such as `library.cub` and `dungeon.cub`.

## Controls

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` | Move |
| `←` `→` or the mouse | Look around |
| `Space` | Open a door, up to two squares away |
| `Shift` | Run |
| `Esc` | Quit |

## Maps

A `.cub` file lists the textures and colors, then the map:

```text
NO ./textures/brick.xpm
SO ./textures/brick.xpm
WE ./textures/brick.xpm
EA ./textures/brick.xpm
DOOR ./textures/door.xpm

F 86,52,44
C 153,63,40

111111
1000D1
10N011
111111
```

| Element | Meaning |
| --- | --- |
| `NO` `SO` `WE` `EA` | Wall textures |
| `DOOR` | Door texture, needed if the map has a door |
| `F`, `C` | Floor and ceiling colors (red, green, blue) |
| `1`, `0`, `D` | Wall, floor, door |
| `N` `S` `W` `E` | Start position and direction, exactly one |

The program refuses a map that is not closed by walls, an unknown character, a missing or repeated element, and colors outside 0 to 255. The torches appear when both `NO` and `SO` use `brick.xpm`.

## How it works

For each column of the 1920 × 1080 window:

1. A ray leaves the player in the direction of that column.
2. The DDA algorithm moves the ray from square to square until it meets a wall or a door.
3. The distance gives the height of the wall. The program uses the distance to the camera plane, which avoids the fisheye effect.
4. The matching column of the texture is drawn.

| Path | Content |
| --- | --- |
| `srcs/parsing/` | Reading and checking the `.cub` file |
| `srcs/render/raycasting.c` | Rays, distances and choice of texture |
| `srcs/render/draw_textures.c` | Walls, floor and ceiling |
| `srcs/render/move.c`, `door.c`, `minimap.c` | Movement, doors and minimap |

## Credits

Some textures come from the [SimonKraft](https://www.planetminecraft.com/texture-pack/simonkraft/) pack and from Wolfenstein 3D (id Software). See the README files in `textures/`.
