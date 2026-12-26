<img src="pictures/banner.svg" alt="Jolt" width="100%">

# Jolt's brand

The logo, the app icons and the colors of [Jolt](https://github.com/jolteditor/jolt).

## Logo

The bolt is made of lines of code. The name stands beside it, with a yellow dot on the j.

<img src="logo/overview.svg" alt="The logo, the stacked logo and the bolt, on black and on white" width="100%">

| File in `logo` | Use |
|---|---|
| `jolt-on-black` | The logo. Black is the main background |
| `jolt-on-white` | For pages that are white |
| `stacked-on-black`, `stacked-on-white` | For narrow places, with the name under the bolt |
| `mark-on-black`, `mark-on-white` | The bolt alone |

Each one is there as `.svg` and as a large `.png`. Both are transparent: "black" and "white" are the backgrounds they are
drawn for. Take the `.svg` where possible.

- **On another background**, such as a photo or a color, use the app icon, which brings its own black.
- **When it is small on white**, less than 24 px high, use the app icon as well: the yellow fades there.
- **The colors, the shapes and the distances stay as they are**, also when the size changes.

## Colors

| | Color | Hex | RGB | HSL | In the logo |
|---|---|---|---|---|---|
| <img src="colors/black.svg" alt=""> | Black | `#111317` | 17, 19, 23 | 220°, 15%, 8% | The background. On white, the bolt's other words and the letters |
| <img src="colors/white.svg" alt=""> | White | `#FFFFFF` | 255, 255, 255 | 0°, 0%, 100% | On black, the bolt's other words and the letters |
| <img src="colors/yellow.svg" alt=""> | Yellow | `#FFD21F` | 255, 210, 31 | 48°, 100%, 56% | Five words of the bolt and the dot of the j |

The yellow is the same on every background. The values are sRGB.

Text needs a contrast of at least 4.5:

| | On black | On white | On yellow |
|---|---|---|---|
| **Black** | | 18.6 | 12.8 |
| **White** | 18.6 | | 1.5, not for text |
| **Yellow** | 12.8 | 1.5, not for text | |

These grays go with them on the [website](https://github.com/jolteditor/website). They aren't part of the logo.

| | Hex | Use |
|---|---|---|
| <img src="colors/panel.svg" alt=""> | `#1C1F25` | Panels on black |
| <img src="colors/unlit.svg" alt=""> | `#262A33` | Lines of the bolt that aren't lit, when it is a menu |
| <img src="colors/edge.svg" alt=""> | `#3A3E46` | Edges of pictures |
| <img src="colors/gray.svg" alt=""> | `#B4B8C0` | Text that is less important |

## App icon

<img src="icon/jolt.svg" alt="The app icon" width="128">

The bolt on a black square, for Jolt itself and wherever a square picture is needed.

| File in `icon` | Use |
|---|---|
| `jolt.svg` | The drawing |
| `jolt.icns` | macOS |
| `jolt.ico` | Windows |
| `jolt-16.png` to `jolt-512.png` | Linux, and anywhere else that needs a fixed size |

The small sizes are drawn for whole pixels: at 16 px the bolt is wider, as its lines are only one pixel high, and at 20 px, which
is only in `jolt.ico`, it has five lines. Don't make them by shrinking a larger one.

### Canary

<img src="icon/jolt-canary.svg" alt="The icon of Jolt Canary" width="128">

The icon of Jolt Canary, the app with the newest builds. It has a border of lines and a canary, and is only for that app.

| File in `icon` | Use |
|---|---|
| `jolt-canary.svg` | The drawing |
| `jolt-canary.icns` | macOS |
| `jolt-canary.ico` | Windows |
| `jolt-canary-16.png` to `jolt-canary-512.png` | Linux, and anywhere else that needs a fixed size |

- **The bolt is the same** as in Jolt's icon, with the same size and place.
- **The border's lines are as thick as the bolt's**, and as far from each other. Each side has one white line. At the bottom it
  is a dot beside the bird's tail.
- **In the small sizes the border is thinner**, as the bolt leaves less room, and at 40 px and below the bottom is all yellow.

## Pictures

| File in `pictures` | Size | Use |
|---|---|---|
| `avatar` | 1024 × 1024 | The picture of an account |
| `social` | 1280 × 640 | The picture that shows with links to a repository or to the website |
| `banner` | 1280 × 360 | The top of a README |

## The bolt's shape

The bolt is 36 units wide and 56 high. It has seven lines, each 5.6 high with round ends, and 8.4 from one to the next.
Each line has two words with 2.4 between them. The second color is white on black, and black on white.

| Line | Starts at | First word | Second word |
|---|---|---|---|
| 1 | 16 | 6, yellow | 11.6 |
| 2 | 11 | 11 | 6.6, yellow |
| 3 | 6 | 6 | 11.6 |
| 4 | 0 | 14, yellow | 19.6 |
| 5 | 12 | 11 | 6.6, yellow |
| 6 | 7 | 6, yellow | 11.6 |
| 7 | 2 | 11 | 6.6 |

## Letters

The name is set in [Nunito](https://github.com/googlefonts/nunito) at its heaviest weight, 1000. The files have it as
outlines, so no font is needed. The website uses Nunito for text and [IBM Plex Mono](https://github.com/IBM/plex) for
commands. Both fonts are under the SIL Open Font License.

## License

The files are under the [Apache License 2.0](LICENSE), like Jolt. Its section 6 leaves out the rights to the name and the
logo as trademarks: use them to refer to Jolt, not for another product.
