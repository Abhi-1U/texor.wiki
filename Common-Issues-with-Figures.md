This page will describe some of the common issues faced with Images/Figures when converting articles:

#### 1. PNG Converted from PDF did not render correctly 
The `texor` package does not convert the PDFs into PNGs. This is handled by `pdftools` using `poppler utils`. Some older versions of `poppler` might miss out on some fonts or bug fixes. To avoid this please install the latest `poppler utils` available for your distribution. 

#### 2. How to include Multi-Page PDF files ?
Currently there is no automated solution to fix this issue, but `texor` package identifies if the pdf file is multi-paged and it will generate png files of every page. So you can include the original multi-pdf file once and rename the other included pdf files as `filename_pageno.png`

for example this figure environment will not convert properly as there are multiple pages in this and the naming will change for the rasterized png files.

``` latex
\begin{figure}
\includegraphics[page=1]{plots.pdf}\includegraphics[page=2]{plots.pdf}
\includegraphics[page=3]{plots.pdf}\includegraphics[page=4]{plots.pdf}
\caption{ A few output plots}
\label{fig:1}
\end{figure}
```
Instead you can declare the figure block as this and remove the dummy figure block later in Rmd : 
``` latex
\begin{figure}
% a dummy pdf image to invoke the pdf-to-png conversion
% remove this image from the figure environment later in Rmd
\includegraphics[page=1]{plots.pdf}
%
%
\includegraphics[page=1]{plots_1.png}\includegraphics[page=2]{plots_2.png}
\includegraphics[page=3]{plots_3.png}\includegraphics[page=4]{plots_4.png}
\caption{ A few output plots}
\label{fig:1}
\end{figure}
```