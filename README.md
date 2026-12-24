# AutoIt-Graphics

A family of autonomous, dependency-free AutoIt UDFs for 2D graphics, images and text
on Windows. They drive the native Direct2D, DirectWrite and Windows Imaging Component
(WIC) COM vtables directly through `DllCallAddress`: no SDK, no `ObjCreateInterface`,
no binary to ship, nothing to register. Only DLLs already present in Windows are used
(`d2d1.dll`, `dwrite.dll`, `windowscodecs.dll`) and they are kept loaded with `DllOpen`.

This repository is the map: one README, no code. Each family lives in its own
repository and stays autonomous.

## The family at a glance

| Repository | Role | Version | Public functions | Depends on |
| --- | --- | --- | --- | --- |
| [IWICImaging](https://github.com/Numeric3/IWICImaging) | Images: decode, encode, transform, pixels, metadata, installed components | 0.7.0 | 47 | nothing |
| [D2DEx](https://github.com/Numeric3/D2DEx) | Drawing: factories, HWND/DC targets, brushes (solid, linear and radial gradients), geometry, bitmaps (memory and WIC), text layouts, layers, matrices | 1.1.0 | 60 | nothing |
| [DWriteEx](https://github.com/Numeric3/DWriteEx) | Text: font collection and family names, text formats, layouts, metrics | 1.1.0 | 17 | nothing |
| [GfxEx](https://github.com/Numeric3/GfxEx) | Facade: canvases, shapes, text, images, save, in a few calls | 1.1.0 | 25 | pins the three in `lib\` |

    IWICImaging (images)   D2DEx (drawing)   DWriteEx (text)
                  \              |              /
                        GfxEx (simple facade)

- The three families **never include each other**. They exchange opaque pointers at the
  call site: `_WIC_Ptr` gives a raw `IWICBitmapSource *` to `_D2X_RT_CreateBitmapFromWIC`
  (or `_WIC_ExportPixels` gives premultiplied pixels to `_D2X_RT_CreateBitmapFromMemory`),
  `_DW_Ptr` gives a raw `IDWriteTextFormat *` to `_D2X_RT_DrawText` and a raw
  `IDWriteTextLayout *` to `_D2X_RT_DrawTextLayout`.
- `GfxEx` is the only layer that includes several families: it ships pinned copies in
  its `lib\` folder (`lib\IWICImaging.au3`, `lib\D2DEx.au3`, `lib\DWriteEx.au3`), so a
  user can depend on GfxEx alone.

## Install order

1. **Simple path - install GfxEx only.** Copy the `GfxEx` folder (`GfxEx.au3` + `lib\`)
   next to your script and write `#include "GfxEx.au3"`. That is all: the three
   families travel inside `lib\`.
2. **Building blocks - install the families you need.** Copy `IWICImaging.au3`,
   `D2DEx.au3` and/or `DWriteEx.au3` next to your script and include what you use.
   Each one is self-contained; install them in any order.
3. **Updating a family inside GfxEx.** Copy the new `<Family>.au3` over
   `GfxEx\lib\<Family>.au3`, then re-run `GfxEx\tests\T81_GfxEx.au3` on x86 and x64.
   The versions pinned by GfxEx 1.1.0 (IWICImaging 0.7.0, D2DEx 1.1.0, DWriteEx 1.1.0)
   are listed in its README.

## Composition example

### With the facade - a whole image in a few calls

```autoit
#include "GfxEx.au3"

_Gfx_Init()
Local $h = _Gfx_CanvasCreate(640, 360, 0xFF1B2430)
_Gfx_FillRoundRect($h, 40, 40, 600, 320, 18, 0xFF2A3646)      ; left, top, right, bottom, radius
_Gfx_FillEllipse($h, 140, 180, 50, 50, 0xFFE91E63)            ; centre x, y, radius x, y
_Gfx_Text($h, "Hello graphics", 250, 120, 40, 0xFFFFFFFF, "Arial", $GFX_WEIGHT_BOLD)
_Gfx_Image($h, "photo.png", 250, 190, 200, 0)                 ; any image file that exists
_Gfx_CanvasSave($h, "out.png")
_Gfx_CanvasRelease($h)
_Gfx_Shutdown()
```

Each call draws immediately (the facade opens and closes its own batch); wrap a group in
`_Gfx_Begin($h)` / `_Gfx_End($h)` to send everything in one batch. Complete runnable
examples live in the GfxEx repository: `examples\Ex_1_Card.au3` and
`examples\Ex_2_Compose.au3` (the second one builds a badge with WIC, composes it with
shapes and text in one batch and saves the result as PNG).

### Without the facade - the families meet on a DC render target

This complete script (verified on x86 and x64) creates a 32-bit DIB, puts a Direct2D DC
render target on it, asks DirectWrite for a text format and hands its opaque pointer to
Direct2D, then counts the lit pixels in the DIB. Each family keeps its own handle table.

```autoit
#include "D2DEx.au3"
#include "DWriteEx.au3"

; 1. A 32-bit top-down DIB and its memory DC (plain GDI, no dependency)
Local $iW = 420, $iH = 90
Local $tBmi = DllStructCreate("dword biSize; long biWidth; long biHeight; word biPlanes; word biBitCount; dword biCompression; dword biSizeImage; long biXPelsPerMeter; long biYPelsPerMeter; dword biClrUsed; dword biClrImportant")
DllStructSetData($tBmi, "biSize", 40)
DllStructSetData($tBmi, "biWidth", $iW)
DllStructSetData($tBmi, "biHeight", -$iH)
DllStructSetData($tBmi, "biPlanes", 1)
DllStructSetData($tBmi, "biBitCount", 32)
Local $tBits = DllStructCreate("ptr")
Local $hDib = DllCall("gdi32.dll", "handle", "CreateDIBSection", "handle", 0, "ptr", DllStructGetPtr($tBmi), "uint", 0, "ptr", DllStructGetPtr($tBits), "handle", 0, "dword", 0)[0]
Local $hDc = DllCall("gdi32.dll", "handle", "CreateCompatibleDC", "handle", 0)[0]
Local $hOld = DllCall("gdi32.dll", "handle", "SelectObject", "handle", $hDc, "handle", $hDib)[0]

; 2. Direct2D on that DC
Local $hD2d = _D2X_CreateFactory()
Local $hRT = _D2X_Factory_CreateDCRenderTarget($hD2d)
Local $tClip = DllStructCreate("long Left; long Top; long Right; long Bottom")
DllStructSetData($tClip, "Right", $iW)
DllStructSetData($tClip, "Bottom", $iH)
_D2X_DCRT_BindDC($hRT, $hDc, $tClip)
Local $hBrush = _D2X_RT_CreateSolidColorBrush($hRT, 0xFFFFFFFF)

; 3. DirectWrite format, handed to Direct2D as an opaque pointer
Local $hDw = _DW_CreateFactory()
Local $hFmt = _DW_Factory_CreateTextFormat($hDw, "Arial", 30, 700)
Local $tLayout = DllStructCreate("float Left; float Top; float Right; float Bottom")
DllStructSetData($tLayout, "Right", $iW)
DllStructSetData($tLayout, "Bottom", $iH)
_D2X_RT_BeginDraw($hRT)
_D2X_RT_Clear($hRT, 0xFF1B2430)
_D2X_RT_DrawText($hRT, "Hello WIC/D2D/DW", _DW_Ptr($hFmt), $tLayout, $hBrush)
Local $iHr = _D2X_RT_EndDraw($hRT)   ; always check it: 0 = success

; 4. The DIB now holds the premultiplied BGRA pixels
Local $tPix = DllStructCreate("dword[" & ($iW * $iH) & "]", DllStructGetData($tBits, 1))
Local $iLit = 0
For $i = 1 To $iW * $iH
	If BitAND(DllStructGetData($tPix, 1, $i), 0xFFFFFF) <> 0 Then $iLit += 1
Next
ConsoleWrite("EndDraw = 0x" & Hex($iHr, 8) & ", lit pixels = " & $iLit & @CRLF)

_D2X_Release($hBrush)
_D2X_Release($hRT)
_D2X_Release($hD2d)
_DW_Release($hFmt)
_DW_Release($hDw)
DllCall("gdi32.dll", "handle", "SelectObject", "handle", $hDc, "handle", $hOld)
DllCall("gdi32.dll", "bool", "DeleteDC", "handle", $hDc)
DllCall("gdi32.dll", "bool", "DeleteObject", "handle", $hDib)
If $iHr = 0 And $iLit > 200 Then Exit 0
Exit 1
```

Images join the same target natively: convert the WIC handle to one premultiplied
source (`_WIC_Convert($hWic, "PBGRA32")`), give its raw pointer (`_WIC_Ptr`) to
`_D2X_RT_CreateBitmapFromWIC($hRT, $pSource, 1)`, then `_D2X_RT_DrawBitmap` blends it
on the DC target - no pixel copy through AutoIt (this is how `GfxEx.au3` does it
internally). The memory path still exists: `_WIC_ExportPixels($hWic, "PBGRA32")`
returns a buffer that `_D2X_RT_CreateBitmapFromMemory($hRT, $iW, $iH, $tPix)` accepts
directly.

## What every repository guarantees

- **MIT license**, Copyright (c) 2026 Numeric1; author Numeric1 (Numeric3 on GitHub).
- **English, ASCII** source and comments, `#FUNCTION#` header on every public function
  (parameters, return values, `@error` contract, related functions) and every function
  listed in the file index.
- **Generation-checked handles**: a released handle, or a handle from before Shutdown,
  is rejected forever with a documented `@error`.
- **Checked HRESULTs**: every method that returns one is checked; failures surface as
  a return value and/or `@error` / `@extended`, never as a silent `True`.
- **Autonomous repositories**: UDF + `tests\` + README + LICENSE + CHANGELOG +
  `.gitignore` + GitHub Actions workflow.
- **Verified subsets only**: each public function is exercised by the self-test on
  both architectures; what is not yet verified is not shipped.

## Tests and CI

Every repository has a self-test that writes a report next to the script and exits 0
only when every check passes. GitHub Actions installs AutoIt with Chocolatey and runs
the self-test with `AutoIt3.exe` (x86) then `AutoIt3_x64.exe` (x64); the job fails on a
non-zero exit code.

| Repository | Self-test | Checks (x86 and x64) |
| --- | --- | --- |
| IWICImaging | `tests\IWIC_SelfTest.au3` | 98 |
| D2DEx | `tests\T80_D2DEx.au3` | 68 |
| DWriteEx | `tests\T79_DWriteEx.au3` | 26 |
| GfxEx | `tests\T81_GfxEx.au3` | 114 |

Run one locally:

    cd tests
    AutoIt3.exe T81_GfxEx.au3
    AutoIt3_x64.exe T81_GfxEx.au3

## Known limits and next steps

- GfxEx caches up to 16 DirectWrite text formats (family / size / weight / alignment,
  oldest evicted when full, released on `_Gfx_Shutdown`); it does not cache Direct2D
  bitmaps for `_Gfx_ImageHandle` (created and released per call). Its transparent saves
  target PNG/BMP/TIFF (JPEG has no alpha).
- WIC `IWICBitmapCodecInfo` details (file extensions, MIME types, colour management
  flags), Direct2D saved drawing state (`ID2D1DrawingStateBlock`), effects and geometry
  transforms are not covered yet.
- `_D2X_RT_CreateBitmapFromWIC` with the default properties expects a premultiplied
  PBGRA32 source; with properties NULL (`-1`) it only accepts pixel formats Direct2D
  knows (a straight BGRA32 source is refused, not crashed).
- Next candidates: a saved drawing state, Direct2D effects, a bitmap cache in GfxEx, a
  shared COM helper if the duplication between families becomes painful (it would be
  copied inside each repository, never included from outside).

## License

MIT - Copyright (c) 2026 Numeric1. Use it, ship it, sell what you build with it.
Each repository carries its own LICENSE file with the same terms.
