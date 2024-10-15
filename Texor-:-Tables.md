## Table handling

Tables are commonly used in articles to display data in a tabular format. However, there are differences in the way tables are handled by LaTeX and HTML. 

LaTeX tables have more customization and are usually optimized for printing, whereas the web articles need tables optimized for varying sizes of media. 

pandoc converts most of the tables somewhat easily, but is unable to do well with table customization packages and complex tables.

Some pandoc extensions are used in order to tackle them, they are : `simple_tables`, `pipe_tables`

Limited Multicolumn support is included^[Multicolumn support is not available for `kable()` tables].

```latex
\begin{table}[t!]
\begin{tabular}{l | llll }
 \hline
EXAMPLE & $X$  & & $Y$ & \\
 \hline
  & 1 & 2 & 1 & 2 \\
 EX1  & X11 & X12 &  Y11  & Y12 \\
 EX2  & X21 & X22 &  Y21  & Y22 \\
 EX3  & X31 & X32 &  Y31  & Y32 \\
 EX4  & X41 & X42 &  Y41  & Y42\\
 EX5  & X51 & X52 &  Y51  & Y52 \\
\hline
\end{tabular}
\label{table1} \caption{An Example Table}
\end{table}
```

## `Kable()` tables

In newer versions^[Version 1.5.0 and above] of the `texor` package, the default tables generated are included using `kable()` function. The data is stored within a csv file and has support for multiple data/object types. However there are some limitations with handling a wide variety of tables available in LaTeX. Hence, in case the `texor` package recognizes some complex table, in order to retain the table structure and preserve the data in the article, the package will fallback to simpler markdown tables for the rest of the document. 

```` r
::: {#table1}
```{r table-1, echo = FALSE, results = 'asis'}
table_1_data <- read.csv("table_data_1.csv")
knitr::kable(table_1_data, caption="An Example Table")
```
:::
````

with the data tucked away in a csv file.

```csv
EXAMPLE ,$X$ ,  ,$Y$ , 
  ,1 ,2 ,1 ,2
EX1 ,X11 ,X12 ,Y11 ,Y12
EX2 ,X21 ,X22 ,Y21 ,Y22
EX3 ,X31 ,X32 ,Y31 ,Y32
EX4 ,X41 ,X42 ,Y41 ,Y42
EX5 ,X51 ,X52 ,Y51 ,Y52
```


However, if you choose to use the option `kable_tab = FALSE` the resulting markdown generated would look like 

```markdown
::: {#table1}
  -------------------------------------
  EXAMPLE   \(X\)         \(Y\)   
  --------- ------- ----- ------- -----
            1       2     1       2

  EX1       X11     X12   Y11     Y12

  EX2       X21     X22   Y21     Y22

  EX3       X31     X32   Y31     Y32

  EX4       X41     X42   Y41     Y42

  EX5       X51     X52   Y51     Y52
  -------------------------------------

  : Table 1: An Example Table
:::
```

## Notes
1. The table data is parsed and converted into a csv file using [this](https://github.com/Abhi-1U/table-code-chunk) Lua filter which is open source
and available under MIT License.
2. The tables will be converted to `kable()` tables by default, unless some complex
LaTeX table is identified, beyond which the package will fallback to simpler markdown
tables.
3. Provision for wide tables is provided which can span across multiple tables within the document.
4. Although some support for including `CodeBlocks` inside of tables exists, it is not the best and
can have unintended side effects.
5. Markdown tables have their captions appended with table numbering, reflected in the references as well. This is static for the document, which will require modifications if you want to add/ re-position the tables
in the converted article.
