# X-mount lens index

A filterable, sortable index of 397 lenses for Fujifilm X-mount cameras: Fujinon XF and XC plus third-party photo and cine lenses.

**Open it:** https://droggen.github.io/xmount-lens-index/

- Focal length coverage chart, filters and a sortable specification table.
- Sources, corrections and known gaps are listed in the notes below the table.
- Owned and starred marks are kept only in your browser's local storage.

## Development

The whole application is `index.html`: no build step, no server code and no dependencies apart from the Archivo font from Google Fonts. The lens data is the `RAW` array and the distortion data is the `DIST` object. To run it locally, open the file in a browser.

## License

The [MIT license](LICENSE) covers the code. Distortion figures marked "Lensfun raw calibration" are derived from the [Lensfun](https://github.com/lensfun/lensfun) database, licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
