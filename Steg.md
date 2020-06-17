Good Lists
* https://web.archive.org/web/20200613041321/https://0xrick.github.io/lists/stego/
* https://github.com/JohnHammond/ctf-katana#Steganography
* https://georgeom.net/StegOnline/checklist
# Text

## Homoglyph
* [Twitter Secret Messages](https://holloway.nz/steg/) - [Code](https://github.com/holloway/steg-of-the-dump)
* https://www.irongeek.com/i.php?page=security/unicode-steganography-homoglyph-encoder

## Snow (Whitespaces)
`stegsnow`

# Sound
Audacity to look at spectogram, etc.

Steg: https://github.com/pavanchhatpar/wav-steg-py

## DTMF decoder
http://dialabc.com/sound/detect/index.html

# Images
| Tool | JPEG | PNG | BMP | Others | Password? |
| -------------------------- | ------------------ | ------------------ | ------------------ | ------- | - |
| [jsteg][jsteg]             | :heavy_check_mark: |                    |                    |         |   |
| [Steghide][steghide]       | :heavy_check_mark: |                    | :heavy_check_mark: | AU, WAV | Optional |
| [zsteg][zsteg]             |                    | :heavy_check_mark: | :heavy_check_mark: |         |   |
| [Stegsolve][Stegsolve.jar] | :heavy_check_mark: |                    | :heavy_check_mark: |         |   |


## JPEG
https://github.com/lukechampine/jsteg

## Steghide
`steghide --extract -sf doh.jpg`

## zsteg
`zteg -a something.bmp`

# Esoteric language
## Piet
https://www.bertnase.de/npiet/npiet-execute.php

[jsteg]: https://github.com/lukechampine/jsteg
[steghide]: http://steghide.sourceforge.net/documentation/manpage.php
[zsteg]: https://github.com/zed-0xff/zsteg
[Stegsolve.jar]: http://www.caesum.com/handbook/Stegsolve.jar