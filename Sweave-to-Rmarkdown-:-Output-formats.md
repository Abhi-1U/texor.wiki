## 1. Bookdown

The `bookdown` output format is the most common choice for `output_format` option, this will use `bookdown::html_document2` for the vignette.

### Notes

1. `bookdown` option includes an header file with custom JavaScript to incorporate section numbering and normal equation numbering (i.e. eq 1,2,3,.. instead of 1.1,1.2,2.1,3.1,..), this will be included when `autonumber_sec`  is set to `TRUE`.
2. `bookdown` option will set the math_mode to `katex` by default unless `autonumber_eq` option is set to `TRUE`, where the math_mode is `mathjax`.
3. Ultimately you can modify the generated R markdown however you want for the desired format.

## 2. Litedown

For a lightweight html vignette, set the option `output_format` to `litedown`, which will use `litedown::html_format` for the vignette.


### Notes

1. Some functionality like bibliography/footnotes might be lost in `litedown` as of now as it is an experimental package.

## 3. BiocStyle

Commonly used among bioconductor vignettes, set the option `output_format` to `biocstyle` which will use `BiocStyle::html_document` for the vignette.

