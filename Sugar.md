Sugar is a graphical mono-space font that is embedded in Raisin for running the console with. The basic Sugar font with 352 characters, that covers the Basic Latin, Latin-1 Supplement and Latin Extended-A (from 0x20 to 0x17F) UNICODE blocks, and extra characters mapped to where the 0x79-0x9F characters would be. The 0x79-0x9F character range is not specified by UNICODE, but this way I could supply system specific symbols to the basic set.

Of course Sugar isn't the only font that Raisin could use as the console font. It is only supplied for fall-back.

# Format #

Raisin should be as mobile as possible, and consist as few support file as possible. Also it must be light-weighted as well, so it is not the full UNICODE table. For this, I've choose a format that can be embedded in to the executable, and it was XPM. It has a drawback, that that transparent pixels has a fix RGBA value of (0, 0, 0, 0) and cannot be (255, 255, 255, 0) which would have it's benefit when the font is scaled.

# Special Characters #

This table contains only the 0x79-0x9F 33 characters. There were other prototypes made of Raisin, where I originally used some characters, but in later versions I could replace them with code generated image.
If these characters present in other subset of the UNICODE, then those will be used instead of these.
Some of the map only made to be able to supply more characters than 33.
The selection of these characters not only made by need but also which characters I like to be present.

| Position in image | Ch | Mapped code-points | Description |
| --: | :-: | :-- | :-- |
| 0x79 | `⌫` | u232B | Delete to the left |
| 0x80 | ![jal] | uE001 | A character represents my digital artistic signature (signature that is used for art) "JÁL" |
| 0x81 | | uE800 | Split orb |
| 0x82 | `` | uEFFF, uF8FF | An apple |
| 0x83 | `–` | u2013 | En-dash |
| 0x84 | `—` | u2014 | Em-dash |
| 0x85 | ![tux] | uE000 | Tux |
| 0x86 | | - | Quarter-high block *Obsolete* |
| 0x87 | | - | Half-high block *Obsolete* |
| 0x88 | `‘` | u2018 | Left single quotation mark |
| 0x89 | `’` | u2019 | Right single quotation mark |
| 0x8A | `‚` | u201A | Single low-9 quotation mark |
| 0x8B | `‛` | u201B | Single high-reversed-9 quotation mark |
| 0x8C | `“` | u201C | Left double quotation mark |
| 0x8D | `”` | u201D | Right double quotation mark |
| 0x8E | `„` | u201E | Double low-9 quotation mark |
| 0x8F | `‟` | u201F | Double high-reversed-9 quotation mark |
| 0x90 | `⌥` | u2325 | Option key |
| 0x91 | `⇧` | u21E7 | Upward white key |
| 0x92 | `•` | u2022 | Bullet |
| 0x93 | `⌘` | u2318 | Place of interest sign |
| 0x94 | ![planes] | uE7FF | Four planes |
| 0x95 | `⇪` | u21EA | Upward white arrow from bar |
| 0x96 | | uE7FD | Orange |
| 0x97 | | uE7FE | Green |
| 0x98 | `▸` | u25B8, u2192 | Black right-pointing small triangle |
| 0x99 | `◂` | u25C2, u2190 | Black left-pointing small triangle |
| 0x9A | `▴` | u25B4, u2191 | Black up-pointing small triangle |
| 0x9B | `▾` | u25BE, u2193 | Black down-pointing small triangle |
| 0x9C | `◆` | u25C6 | Black diamond |
| 0x9D | `�` | uFFFD | Replacement character |
| 0x9E | `™` | u2122 | Trade mark sign |
| 0x9F | `€` | u20AC | Euro sign |

# More characters #

Sugar won't stop with 352 characters. It is planned, that other characters could be supplied for Raisin as shared libraries, that will cover one or more UNICODE blocks per library. More character sets will be maintained here @ GitHub, but not needed to be redistributed for Raisin if not used.



   [jal]: images/jal.png
   [tux]: images/tux.png
   [planes]: images/tiles.png