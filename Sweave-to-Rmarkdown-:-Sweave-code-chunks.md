## Sweave code chunks

With updates to the `texor` package we were able to add support for Sweave articles which included retaining the code chunks with parameters. This functionality is not found natively in LaTeX, hence unsupported in pandoc as well. 
To add this feature, we designed a custom pandoc reader in Lua, which uses LPEG expressions to separate out the code chunks from the Sweave
document, while retaining the parameters and code.

```r
<<test>>=
1+1
rnorm(30)
@
```


The above Sweave code block would be converted to 


```` r
`r ''````{r test}
1+1
rnorm(30)
```
````

Similarly inline code express in Sweave defined by `\Sexpr{'0.6'}` will be transformed to ``` ` r '0.6'` ```

