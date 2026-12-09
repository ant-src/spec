# `ant/image`

Draft 0.1 · December 2026

`ant/image` is a built-in package (`packages.md` section 12) that decodes PNG, JPEG and GIF, encodes
them, and resizes, crops and draws. It is Go's `image`, `image/png`, `image/jpeg`, `image/gif` and
`golang.org/x/image/draw`, compiled into `ant`. An image is a plain record: a width, a height, and
its pixels as `Bytes`, four bytes to a pixel.

```sh
ant add ant/image
```

```ant
import "ant/image" { Image }

let photo = try Image.decode(try File.readBytes("photo.jpg"))
let small = photo.resize(320, photo.height * 320 / photo.width)
try File.writeBytes("thumb.png", try small.toPng())
```

A script with no project file pins the version in the import: `import "ant/image@1" { Image }`.

## 1. The package

The path is `ant/image` and the version is `1`: a release of Ant only adds to the declarations
below, and a change that breaks a program is the next version, `ant/image@2` (`packages.md` section
12). The wasm build does not have the package.

Every name the package declares is one an Ant module could export. The types are unqualified, and
every function is declared on `Image`, so an import of `{ Image }` brings all eleven, as an import
of a type brings the functions declared on it (`ant-lang.md` section 10). A value reaches them
through `.`, so `photo.resize(320, 180)` is `Image.resize(photo, 320, 180)`.

```
//! Decodes and encodes raster images in PNG, JPEG, and GIF, and resizes, crops, and draws them.

// Image is a picture of width × height pixels. pixels holds four bytes for each pixel, red, green,
// blue, and alpha, row by row from the top left with no gaps between rows, so the pixel at x, y
// starts at byte (y * width + x) * 4. The colors are not premultiplied by alpha: a pixel with alpha
// 0 may hold any color, and is invisible.
type Image = { width: int, height: int, pixels: Bytes }

// Color is one pixel, each channel from 0 to 255, not premultiplied. Color{ r: 255, g: 0, b: 0 } is
// opaque red.
type Color = { r: int, g: int, b: int, a: int = 255 }

// Info is what the header of an encoded image says: its format, "png", "jpeg", or "gif", and its
// size in pixels.
type Info = { format: string, width: int, height: int }

// Nearest takes the nearest source pixel: fast, and blocky when it enlarges.
type Nearest = {}

// Bilinear weighs the source pixels around each point by their distance: smoother than Nearest,
// and faster than CatmullRom.
type Bilinear = {}

// CatmullRom uses the Catmull-Rom cubic: the slowest, and the sharpest when an image shrinks.
type CatmullRom = {}

// Filter is the way Image.resize computes a pixel.
type Filter = Nearest | Bilinear | CatmullRom

// Image.new returns an image of width × height pixels, each fill, transparent by default. It panics
// if width or height is negative, if the pixels would be more than 2^31 − 1 bytes, or if a channel
// of fill is outside 0 to 255.
func Image.new(width: int, height: int, fill: Color = Color{ r: 0, g: 0, b: 0, a: 0 }): Image

// Image.decode decodes a PNG, a JPEG, or a GIF, telling them apart by their first bytes. Of a GIF
// with several frames it returns the first.
func Image.decode(bytes: Bytes): Result[Image, Error]

// Image.info reads only the header of a PNG, a JPEG, or a GIF. Call it first on bytes from outside
// the program: a file of a few bytes can declare an image that takes gigabytes to decode.
func Image.info(bytes: Bytes): Result[Info, Error]

// Image.toPng encodes img as a PNG, without the alpha channel when every pixel is opaque.
func Image.toPng(img: Image): Result[Bytes, Error]

// Image.toJpeg encodes img as a baseline JPEG with 4:2:0 chroma, at quality 1 to 100. A quality
// outside that range is taken as the nearest end. JPEG has no alpha: a pixel's color is
// premultiplied by its alpha first, so a transparent pixel is black.
func Image.toJpeg(img: Image, quality: int = 75): Result[Bytes, Error]

// Image.toGif encodes img as a GIF of one frame, in the 256 colors of the Plan 9 palette with
// Floyd-Steinberg dithering. A pixel's color is premultiplied by its alpha first.
func Image.toGif(img: Image): Result[Bytes, Error]

// Image.at returns the pixel at x, y. It panics if x or y is outside the image.
func Image.at(img: Image, x: int, y: int): Color

// Image.set changes the pixel at x, y to c. It panics if x or y is outside the image, or if a
// channel of c is outside 0 to 255.
func Image.set(img: Image, x: int, y: int, c: Color): void

// Image.crop returns a copy of the width × height pixels of img from x, y. It panics unless that
// rectangle lies inside img.
func Image.crop(img: Image, x: int, y: int, width: int, height: int): Image

// Image.resize returns img scaled to width × height pixels by filter. It panics if width or height
// is negative, or if the pixels would be more than 2^31 − 1 bytes.
func Image.resize(img: Image, width: int, height: int, filter: Filter = CatmullRom{}): Image

// Image.draw draws src over dst with its top left at x, y, blending by src's alpha. The parts of
// src that fall outside dst are left out, so x and y may be negative.
func Image.draw(dst: Image, src: Image, x: int, y: int): void
```

## 2. Semantics

Where the package does what Go does, it follows Go: a file that Go decodes, it decodes, the bytes an
encoder writes are the bytes Go's encoder writes for the same pixels, and a case this document
leaves open is Go's.

- **A malformed image is a program error.** Every function given an `Image` whose `pixels` does not
  hold `width × height × 4` bytes, or whose width or height is negative, panics before it does
  anything. The fields are public and `pixels` can grow, so a program can make such a record, as it
  can call `Bytes.copy` with a range that does not fit.
- **Failures of data are `Err`.** A decoder's messages are Go's, such as `image: unknown format` and
  `png: invalid format: invalid checksum`. An image whose pixels would be more than 2^31 − 1 bytes,
  the most that `Bytes.new` makes, is `Err` from `decode` before anything is decoded, with the
  message `image: too large` and its size, as `image: too large: 60000x60000 pixels`. An encoder
  returns Go's error for a size its format cannot hold: no side of 65,536 pixels or more in JPEG and
  GIF, and no image without pixels in PNG.
- **What a decoder makes.** Go returns each file in its own layout, and `decode` converts it to the
  one layout. A 16-bit PNG keeps the high byte of each channel. A paletted PNG or a GIF becomes the
  colors of its palette, and the transparent index alpha 0. A grayscale image gets three equal
  channels. A JPEG is converted from YCbCr, and a CMYK JPEG from CMYK, as Go converts them.
- **The size is the header's.** `decode` returns an image of the size that `info` reports. The first
  frame of a GIF may cover only a part of it, and the rest is then transparent. The pixels are new:
  they share nothing with the bytes that were decoded.
- **What Go does not do.** EXIF orientation is not applied, so a photo from a phone may come out on
  its side. Color profiles, gamma and the PNG text chunks are ignored. Arithmetic-coded, 12-bit and
  lossless JPEGs are `Err`, as Go reports them.
- **The filters** are those of `golang.org/x/image/draw`: `Nearest` is its `NearestNeighbor`,
  `Bilinear` its `BiLinear`, and `CatmullRom` its `CatmullRom`.
- **Resizing and drawing blend in premultiplied alpha,** as Go does, so the color of a transparent
  pixel does not bleed into its neighbors. A result is rounded back to 8 bits a channel, so a pixel
  that is not opaque may differ by one from the exact value, also a pixel of `dst` under a
  transparent pixel of `src`. A pixel that comes out with alpha 0 has no color: its four bytes
  are 0.
- **`set` stores, `draw` blends.** `set` writes the four channels as they are given. `draw` puts
  `src` over `dst` by `src`'s alpha, and where `src` is opaque it replaces. An image drawn onto
  itself, or onto an image that shares its `pixels`, is drawn as it was before the call.
- **New images.** `crop` and `resize` return new pixels. `set` and `draw` change `dst` in place and
  no other function changes its argument.
- **Goroutines.** An image is a record over `Bytes`, so it is shared as `Bytes` is (`ant-lang.md`
  section 11). Two goroutines that change one image at once are a data race on its bytes.

## 3. Examples

Bytes from outside the program, checked by their header before they are decoded:

```ant
import "ant/image" { Image }

func load(bytes: Bytes): Result[Image, Error] {
  let info = try Image.info(bytes)
  if info.width * info.height > 50_000_000 {
    return Result.err(Error{ message: "${info.format} of ${info.width}×${info.height} is too large" })
  }
  Image.decode(bytes)
}
```

A photo in a white frame, with a logo in its corner:

```ant
import "ant/image" { Image, Color }

let photo = try Image.decode(try File.readBytes("photo.jpg"))
let logo = try Image.decode(try File.readBytes("logo.png"))
let framed = Image.new(photo.width + 20, photo.height + 20, Color{ r: 255, g: 255, b: 255 })
framed.draw(photo, 10, 10)
framed.draw(logo.resize(16, 16), framed.width - 26, framed.height - 26)
try File.writeBytes("framed.jpg", try framed.toJpeg(quality: 90))
```

Pixels by index, for what the package does not do:

```ant
import "ant/image" { Image }

// gray turns img to shades of gray in place, by the weights of ITU-R BT.601.
func gray(img: Image): void {
  let px = img.pixels
  var i = 0
  while i < len(px) {
    let y = (int(px[i]) * 299 + int(px[i + 1]) * 587 + int(px[i + 2]) * 114) / 1000
    px[i] = byte(y)
    px[i + 1] = byte(y)
    px[i + 2] = byte(y)
    i += 4
  }
}
```
