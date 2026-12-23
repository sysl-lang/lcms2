# lcms2

**Colour management for sysl**, over Little CMS. It reads the ICC profile an image carries, says what
it is, and converts pixels from one profile's colours to another's.

*An independent sysl package for Little CMS. It is not affiliated with or endorsed by its author.*

```
dependencies {
  lcms2 { git = "github.com/sysl-lang/lcms2", version = "0.1.0" }
}
```

**A profile says what an image's numbers mean.** The same three bytes are one red in sRGB and a
stronger one in Display P3, which is what phones photograph in. A program that copies the pixels out
of such a file and leaves the profile behind changes every colour in it. Converting them to sRGB
first is what keeps them:

```sysl
import sh.sysl.lcms2.*

to_srgb(icc: []const u8, pixels: []u8) -> Result[unit, Error]
    val embedded = open(icc)?
    val web      = srgb()?

    if !embedded.same_as(web)?            // an sRGB image needs nothing done to it
        transform(embedded, Rgb8, web, Rgb8)?.apply_in_place(pixels)?

    Ok(())
```

## The API

| | |
|---|---|
| `open(data)` | a `&Profile` from the bytes of an `.icc` file, or what an image embedded |
| `srgb()` | the built-in sRGB |
| `rgb_profile(white, primaries, curve, description)` | a profile from its numbers |
| `gray_profile(white, curve, description)` | the same for grey |
| `Profile.space()` `.class()` `.version()` `.description()` | what it says about itself |
| `Profile.same_as(other, tolerance)` | whether the two show the same colours |
| `Profile.to_bytes()` | the bytes of an `.icc` file, to write or to embed |
| `transform(source, layout, destination, layout, intent, black_point, exact)` | a `&Transform`, for any number of images |
| `Transform.apply(src, dst)` `.apply_in_place(pixels)` | converts pixels |
| `version()` | the Little CMS in use, `"2.20"` |

`D65`, `D50`, `SRGB_PRIMARIES`, `P3_PRIMARIES` and `ADOBE_RGB_PRIMARIES` are the usual numbers:

```sysl
val p3    = rgb_profile(D65, P3_PRIMARIES, Srgb, "Display P3")?
val adobe = rgb_profile(D65, ADOBE_RGB_PRIMARIES, Gamma(563.0 / 256.0), "Compatible with Adobe RGB")?
```

A `Curve` is `Gamma(exponent)`, `Srgb`, `Parametric(g, a, b, c, d)` or `Table(light)`.

### Whether a profile is sRGB

**There are dozens of sRGB profiles, no two with the same bytes**, and a description is only a label.
`same_as` puts several hundred colours through both profiles and measures how far apart they land, in
CIE Lab, relative to each profile's own white. They are the same where the largest difference is within
`tolerance`, by default 1, which is about the smallest difference an eye can see.

The sRGB profiles that come with macOS and with Ghostscript are within 0.03 of the built-in one. A
plain 2.2 gamma, which is often mistaken for sRGB, is 6 away, and Display P3 is 35. It takes under a
millisecond. Profiles with more than four channels cannot be compared.

### Layouts

`Gray8`, `Rgb8`, `Rgba8`, `Cmyk8`, `Gray16`, `Rgb16`, `Rgba16` and `Cmyk16`. The 8-bit ones are
`[]u8` and the 16-bit ones `[]u16`, on each side independently. Pixels are packed, with no padding
between rows.

- **Alpha is copied and never converted.** Where only the source has one it is dropped, and where only
  the destination does it is opaque. Colours premultiplied by their alpha have to be divided by it
  first.
- **In CMYK the largest value is full ink.** A CMYK JPEG written by Photoshop stores the opposite, and
  has to be inverted first.
- **In place needs the same layout on both sides.** Two slices that overlap in any other way are
  refused.

### The options of a transform

| | default | |
|---|---|---|
| `intent` | `RelativeColorimetric` | what happens to colours that do not fit: also `Perceptual`, `Saturation`, `AbsoluteColorimetric` |
| `black_point` | `true` | maps the darkest colour of one profile to the darkest of the other |
| `exact` | `false` | computes every pixel in full rather than through tables |

Between profiles made of primaries and a curve, such as sRGB, Display P3 and Adobe RGB, only
`AbsoluteColorimetric` differs from the rest, and `black_point` changes nothing. Both matter where a
profile holds tables, as a printer's does. Little CMS compensates for the black point whatever is asked
when the intent is `Perceptual` or `Saturation` and the profile is version 4.

**From 8 bits to 8 bits, tables are ten to forty times faster.** Between profiles made of primaries and
a curve the result is within one level of the exact one. With a CMYK profile a few samples in a
hundred are more than one level off, and the worst seen was 18. **With 16 bits on either side the conversion is
always exact**, because Little CMS's tables for a 16-bit source are coarse: from Display P3 to sRGB they
were wrong by up to 15 levels out of 255.

Converting 12 megapixels on an Apple silicon Mac, one thread:

| | |
|---|---|
| RGB, 8 bits, in place | 0.06 to 0.14 s |
| RGBA, 8 bits, in place | 0.2 s |
| CMYK to RGB, 8 bits | 0.5 to 0.6 s |
| RGB, 16 bits, in place | 2.2 to 2.6 s |

Making a transform takes about 1 ms, or 20 to 45 ms from CMYK, so keep one for images that share a
profile.

## Profiles from strangers

An embedded profile is untrusted input. `open` checks the signature and the stated length before
Little CMS sees anything, and copies the bytes. **A profile shorter than it says is `Truncated`**, where
Little CMS would open what there was. Bytes after the stated length are ignored, since some writers pad.

Little CMS reads the rest of a profile only when it is needed, so damage further in appears later, as an
error from `transform` or `same_as`.

## Errors

Every call that can fail answers a `Result`. An `Error` prints as a sentence.

| | |
|---|---|
| `NotProfile` | the bytes have no ICC signature |
| `Truncated(declared, given)` | fewer bytes than the profile says it has |
| `Corrupt(detail)` | Little CMS will not open it |
| `Mismatch(space, layout)` | the profile's colour space is not the pixels' |
| `Unsuited(class)` | a device link, an abstract profile or a list of named inks, none of which says what pixels mean |
| `NoConversion(detail)` | the two profiles cannot be joined, or cannot be compared |
| `PartialPixel(samples, channels)` | a source that ends partway through a pixel |
| `Length(needed, given)` | a destination that does not hold exactly as many pixels as the source |
| `Depth(layout)` | bytes given for a 16-bit layout, or the reverse |
| `Layouts(source, destination)` | in place, between two layouts |
| `Overlap` | a source and a destination that share some of their storage |
| `Setting(what)` | a number no profile can be made from |
| `NoMemory` | Little CMS could not allocate |
| `Failed(detail)` | anything else it reports |

`detail` is Little CMS's own message. **Each handle has its own Little CMS context**, which is where its
messages go. The handler shared by the whole process is never touched, so another user of Little CMS in
the same program keeps its own.

## Handles

`Profile` and `Transform` release Little CMS's storage when their last reference goes. There is no
`close`, and so no using one after closing it. A transform does not need its profiles afterwards.

**A profile made here is the same bytes every time.** Its header says it was created at the start of the
year 2000, rather than now, so writing the same image twice writes the same file. A profile that was
opened answers the bytes it was opened from.

## Requirements

Little CMS **2.14 or later**, with its headers. It is under the MIT licence.

```
brew install little-cms2
sudo apt install liblcms2-dev
sudo pacman -S lcms2
```

The build needs no flags: `pkg-config` is asked where the library is. A consumer's own Homebrew
formula wants `depends_on "little-cms2"`. The structs this package declares are checked against the
installed header at compile time, and so is the version.

`requires { heap = true }`, because Little CMS allocates. Nothing here opens a file or a socket.

## Testing

```
sysl test .
SYSL_EXTRA_CFLAGS="-fsanitize=address -g" sysl test .
```

44 tests, no network.

- **Published colours**: the Display P3 and Adobe RGB colours in the CSS Color 4 tests of
  [web-platform-tests](https://github.com/web-platform-tests/wpt/tree/master/css/css-color), and the
  sRGB colour each one is.
- **The arithmetic**, worked out in the tests from the primaries and the curve, over 20,000 colours.
- **A CMYK profile built byte by byte**, so that its colours are known.
- **Damage**: a profile cut at every length, every byte of the headers changed three ways, and a sample
  of the tables.
- **Other programs**: macOS's `sips`, which converts with ColorSync, is within 2 levels. ImageMagick
  agrees within 1, and uses Little CMS itself. Both are skipped where they are not installed, as are the
  profiles macOS ships.

Each check was seen to fail by breaking what it checks. **Under the command above, AddressSanitizer
covers the sysl half only**, since Little CMS arrives compiled. The suite was also run over a Little CMS
2.20 built with AddressSanitizer, which covers both, and over 2.14.

## What is bound, and what is not

`sh.sysl.lcms2.c` declares 29 of the 297 functions in Little CMS 2.20's `lcms2.h`, those the API above
needs. Every one is a real symbol and nothing in the header is beyond sysl to declare, so there is no C
in this package. The rest, by family:

| | why not |
|---|---|
| Functions without a context, and the shared error handler | they report through state the whole process shares |
| Opening and saving by file name, `FILE *` or I/O handler | a program has its own way to read a file |
| Proofing, multi-profile and extended transforms, gamut alarms, adaptation state | for soft-proofing and prepress rather than for converting images |
| Device links, ink limiting, `.cube` files, abstract and null profiles | recipes for a print workflow; `transform` refuses such profiles |
| Lab, XYZ and OkLab profiles as something to convert to | no pixel layout here holds them. A Lab profile is used inside `same_as` |
| Pipelines, stages, lookup tables, segmented curves, and curve inspection | for writing profiles from measurements |
| Reading and writing single tags, header setters, the profile ID | a profile is opened, compared and written whole. The description is the one tag written |
| Manufacturer, model and copyright texts, and choosing a language | `description` is the text that identifies a profile |
| Named colours, dictionaries, profile sequences | lists that no pixel conversion uses |
| CIECAM02, colour differences, Lab and XYZ arithmetic, white point from a temperature | colour science rather than pixels |
| CGATS/IT8 files, PostScript resources, gamut boundaries, ink coverage and black point detection | separate tools that share the library |
| Plug-ins, and replacing the allocator | they take C callbacks for the life of the process |

Also left out, though the library can do them:

- **Rows with padding, planes, and other channel orders.** Convert a padded image a row at a time.
- **Floating-point and half-float pixels.**
- **Inverted CMYK**, as Photoshop's JPEGs have it.
- **Descriptions with characters above U+FFFF.** Little CMS writes a question mark for one, so
  `rgb_profile` refuses it. They are read correctly.
