This page will describe some of the common issues faced with Images/Figures when converting articles:

#### 1. PNG Converted from PDF did not render correctly 
The `texor` package does not convert the PDFs into PNGs. This is handled by `pdftools` using `poppler utils`. Some older versions of `poppler` might miss out on some fonts or bug fixes. To avoid this please install the latest `poppler utils` available for your distribution. 