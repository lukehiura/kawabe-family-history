# Kawabe Family History

The GitHub Pages library includes English and Japanese web readers and searchable US Letter PDFs (8.5 × 11 inches) for *Nihonbashi Pulpit*, Vol. I, and *Brother Kawabe*. The family history and annotated bibliography are also available on the site.

| Book | English reader | Japanese reader | Editable typesetting |
| --- | --- | --- | --- |
| *Nihonbashi Pulpit*, Vol. I | [Web](vol1-en.html) · [PDF](kawabe-vol1-nipponbashi-kodan-en.pdf) | [Web](vol1-ja.html) · [PDF](kawabe-vol1-nipponbashi-kodan-ja.pdf) | [English](latex/kawabe-vol1-nipponbashi-kodan-en.tex) · [Japanese](latex/kawabe-vol1-nipponbashi-kodan-ja.tex) |
| *Brother Kawabe* | [Web](brother-kawabe-en.html) · [PDF](brother-kawabe-en.pdf) | [Web](brother-kawabe-ja.html) · [PDF](brother-kawabe-ja.pdf) | [English](latex/brother-kawabe-en.tex) · [Japanese](latex/brother-kawabe-ja.tex) |

## Rebuild the PDFs

Install Tectonic and make Baskerville, Avenir Next, Hiragino Mincho ProN W3/W6, Hiragino Kaku Gothic ProN W3/W6, and Arial Unicode MS available to the engine. Run this from the checkout root so the LaTeX files can resolve the illustrations under `images/`.

```sh
cd latex
for source in *.tex; do
    tectonic -o .. "$source" || exit 1
done
```

The four editions share page geometry, fonts, folios, and photo plate formatting in [kawabe-book.sty](latex/kawabe-book.sty).

For text corrections, update the corresponding HTML reader and LaTeX source together, then rebuild the PDF. GitHub Pages serves the checked-in HTML and PDFs directly.

## Source coverage

*Nihonbashi Pulpit* includes 331 original text pages across 30 sermons. The family copy supplies 321 photographed pages. The Japanese transcription and English translation of the other ten pages use the [National Diet Library scan of the 1934 printing](https://dl.ndl.go.jp/pid/1030720), DOI 10.11501/1030720. Both editions give the exact split-PDF locations in their source notes.

The English reading edition includes a voice and continuity pass centered on sermons 27–30 and an editorial appendix. The [previous English text and its detailed per-sermon review notes](https://github.com/lukehiura/kawabe-family-history/blob/646387f/latex/kawabe-vol1-nipponbashi-kodan-en.tex) are available in the repository history. The photograph plates, colophon, and inscription reproduce the family copy.

*Brother Kawabe* uses IMG_9185 through IMG_9280, from the front cover through the back cover. IMG_9217 is a second exposure of page 34. That page appears once in each edition. The portrait postcard is additional archival material.
