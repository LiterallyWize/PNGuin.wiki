### Basic Usage:

```luau
local PNGuin = require(path.to.PNGuin)

local png -- Your PNG data

local pngInfo = PNGuin.Extract(png)
print(`width: {pngInfo.width}, height: {pngInfo.height}`)

local pixelData, elapsed = pngInfo:DecodeRGBA()
print(`decoded in {elapsed} seconds`)

-- pixelData is now a buffer of RGBA ordered pixel data
-- e.g. pixelData can be written to an EditableImage
```

<br>

## Functions

### `PNGuin.Extract(input)`

Parses and extracts info from binary PNG data

| Parameter | Type                | Description    |
| --------- | ------------------- | -------------- |
| input     | `buffer` / `string` | Input PNG data |

| Return              | Description    |
| ------------------- | -------------- |
| [PNGInfo](#pnginfo) | Extracted info |

<br>

### `PNGInfo:DecodeRGBA()`

Decodes pixel data into a `buffer` in RGBA order

| Return   | Description                     |
| -------- | ------------------------------- |
| `buffer` | RGBA pixel data                 |
| `number` | Time taken to decode in seconds |

<br>

## Types

The below types are subject to change *heavily* in major versions!

### `PNGInfo`

| Property   | Type        | Values                  | Description                                                                                              |
| ---------- | ----------- | ----------------------- | -------------------------------------------------------------------------------------------------------- |
| IDAT       | `buffer`    | N/A                     | Contains all collected [IDAT](https://www.libpng.org/pub/png/spec/1.2/PNG-Chunks.html#C.IDAT) chunk data |
| PLTE       | `buffer`    | N/A                     | Contains [PLTE](https://www.libpng.org/pub/png/spec/1.2/PNG-Chunks.html#C.PLTE) chunk data               |
| tRNS       | `buffer`    | N/A                     | Contains [tRNS](https://www.libpng.org/pub/png/spec/1.2/PNG-Chunks.html#C.tRNS) chunk data               |
| width      | `number`    | 0-2<sup>32</sup>        | Width of image (pixels)                                                                                  |
| height     | `number`    | 0-2<sup>32</sup>        | Height of image (pixels)                                                                                 |
| bitDepth   | `number`    | 1-2-4-8-16              | Bit depth of image from [IHDR](https://www.libpng.org/pub/png/spec/1.2/PNG-Chunks.html#C.IHDR)           |
| colorType  | `ColorType` | [ColorType](#colortype) | Color type of image from [IHDR](https://www.libpng.org/pub/png/spec/1.2/PNG-Chunks.html#C.IHDR)          |
| channels   | `number`    | 1-4                     | Number of channels based on color type                                                                   |
| DecodeRGBA | `function`  | N/A                     | See [PNGInfo:DecodeRGBA()](#pnginfodecodergba)                                                           |

<details>
<summary><b>See code</b></summary>

```luau
{
	IDAT: buffer,
	PLTE: buffer,
	tRNS: buffer?,

	width: number,
	height: number,

	bitDepth: number,
	colorType: ColorType,
	hasAlpha: boolean,
	channels: number,

	DecodeRGBA: (self: PNGInfo) -> (buffer, number)
}
```

</details>

<br>

### `ColorType`

| Type     | Values                          |
| -------- | ------------------------------- |
| `string` | Truecolor / Grayscale / Indexed |

<details>
<summary><b>See code</b></summary>

```luau
"Truecolor" | "Grayscale" | "Indexed"
```

</details>

<br>

<div align="center">
	<a href="Installation.md" class="btn"><b>« Previous</b> (Installation)</a>
	ㅤ
	<a href="Encoding.md" class="btn"><b>Next</b> (Encoding) <b>»</b></a>
</div>

<br>