1. Load the SAPA dataset
    load("/Volumes/USB20FD/DataEagre030514.rdata")

2. Load SAPATools
    library(SAPATools)

3.  Plot aspect by group
    plot.aspects(aspect = 'Plasticity', sapa.data = IRTscores, 
             group = 'discipline', facet = FALSE)


