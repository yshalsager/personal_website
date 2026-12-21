+++
title = "Calibre with KFX"
description = "A Docker image for converting e-books with Calibre, including Amazon's KFX format, with 11k+ pulls."
date = "2023-07-03"
group = "books"
weight = 50
tags = ["Docker", "Calibre"]
images = ["https://opengraph.githubassets.com/1/yshalsager/calibre-with-kfx"]
+++

## Highlights

- Runs Calibre's KFX Output plugin with Kindle Previewer under Wine, headless.
- A slim variant generates KFX natively with kfxgen or Boko, no Wine needed.
- Used as the conversion engine behind the [E-Book Converter Bot](../ebook-converter-bot/).

[Docker Hub](https://hub.docker.com/r/yshalsager/calibre-with-kfx) · [Source code](https://github.com/yshalsager/calibre-with-kfx)
