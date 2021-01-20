NanoStringGeomxSet
- NanoStringGeomxSet-subset.R write methods for subsetting NanoStringGeomxSet or test if we can just inherit from nctools?
>negative probes, etc. See RCCset subset function
- NanoStringGeomxSet-munge.R  see if the existing method for RCCset is applicable for geomxset or need to write new
- NanoStringGeomSet-summary.R 
- NanoStringGeomxSet-utils.R - write helper functions here as needed
- writeNanoStringGeomxSet.R - we have this in nctools, not sure if there is a use case for geomxtools
- additional method in NanoStringGeomxSet-class.R for matrix inputs from DSP-DA 


Other Data types:

NGS - 
(protein will be added later)

nCounter - will be analyzed using NCTools. For plots not in NCtools but is useful for nCounter, we should make sure it can be called from NCTools

plexset - should be same as NGS. Add an extra column for plexset.  (to be added later)
Note: Ask Melod or DSP team on how to check if data from Geomx is plexset


Plots
autoplot.R - wrapper function to call the plotting functions to be included in geomx. 
All plots should be in one .R file to keep modularization

>Exploratory 
- NanoStringGeomxSet-autoplot.R  wrapper function for the plots that are accessible in geomxtools
>> spaceplot.R\
>> detectionheatmap.R\

> QC plots
> > To be determined which plots we want to include in the package.
> > Essential QC plots:
AOI QC plots:
- makes sure we flag those failing samples

- NanoStringGeomxSet-qc.R wrapper function for QC - to setQCFlags for GeomxSet for 
QCtype c(probe, AOI, target)
assaytype c(RNA, protein, others)

Note: one QC R file for each

GeomxSet-AOIQC Function
- Set AOI_flags (protocolData) for for failed samples
- input: Quantile to be used in QC
- output: object with QC flags set for those that failed AOI QC

GeomxSet-probeQC Function
- Set probeQC_flags (featureData) for for failed samples
- input: 
- output: object with QC flags set for those that failed AOI QC

GeomxSet-targetQC Function
- Set targetQC_flags (featureData) for for failed samples
- input: type: score test or LOQ,  threshold (p-value, LOQ threshold)
- output: object with QC flags set for those that failed target QC


- NanoStringGeomxSet-normalize.R

NGS normalization
Q3 normalization
Q3 norm with background subtraction
Background norm
Background norm with background subtraction
area or nuclei scaling norm
Compare normalization
heatmap
PCA plots







