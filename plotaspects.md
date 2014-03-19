1. Load the SAPA dataset
    ```r
    load("/Volumes/USB20FD/DataEagre030514.rdata")
    ```

2. Load SAPATools
    ```r
    library(SAPATools)
    ```

3.  Plot aspect by group
    ```r
    plot.aspects(aspect = 'Plasticity', sapa.data = IRTscores, 
             group = 'discipline', facet = FALSE)
    ```

![Plot by aspects](https://raw.github.com/frenchja/SAPATools/master/inst/images/plotaspect.png)
