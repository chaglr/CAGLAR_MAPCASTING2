# mapcasting

My attempt at the raycaster behind 42's cub3D, built on [MLX42](https://github.com/codam-coding-college/MLX42). It's not finished: the map is read, the player's start position and facing (`N`, `S`, `E`, `W`) are found, and the DDA loop walks each ray through the grid until it hits a wall. Textured walls (`src/textures/*.xpm42`) and drawing are in progress, and right now the code doesn't build cleanly.

I'm keeping it public mainly for `raycasting.txt`. It's my Turkish write-up of how raycasting works: one ray per screen column, step through the grid square by square (DDA), measure the perpendicular distance to the wall, and use that to decide how tall the wall slice is on screen.

## Layout

- `src/main.c` reads the map and sets up the player
- `src/dda_raycast.c` handles ray direction, step sizes, the DDA loop and the wall slices
- `src/draw_map.c` is a 2D top-down view for debugging
- `libs/` holds MLX42, my libft and get_next_line

Building needs CMake and GLFW for MLX42.
