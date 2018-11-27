# **Data extraction**

Interrogation of files and data extraction is relatively straightforward. You simply load file(s), select region of interest in the mass spectrum, chromatogram, mobiligram or two-dimensional heatmap, hold **CTRL** and left-mouse drag in the area. Data is either automatically extracted or added to one of several panels.

**Extraction in MS window**

1.  Load file with mass spectrum in it (i.e. Waters .raw)
2.  Select region of interest and hold **CTRL** and left-click and drag over a peak(s).
3.  Ion information will appear a Peak list panel which allows you to extract and compare several ions together.
4.  Once ion is added to the table, in the toolbar of the Peaklist panel click on the Extract button and select Extract... Data will be automatically added to your document.
5.  Extracted data typically include chromatogram, mobiligram and 2D heatmap for selected peak.
6.  See **Figure 1** for example of selected peaks.

**Extraction in RT window**

1.  Load file with chromatogram (i.e. Waters .raw)
2.  Select region of interest and hold **CTRL** and left-click and drag over it.
3.  Data will be automatically added to the document.
4.  Extracted data includes mass spectrum for specified chromatographic region.

**Extracted in 1D window**

1.  Load file with mobiligram (i.e. Waters .raw)
2.  Select region of interest and hold **CTRL** and left-click and drag over it.
3.  Data will be automatically added to the document.
4.  Extracted data includes mass spectrum for specified drift time region.

**Extracted using Extraction panel**

The extraction panel (accessible via shortcut **SHIFT+1**) allows extraction MS, RT, 1D and 2D data from any allowed file (i.e. Waters .raw). In the panel you can specify m/z, chromatographic and drift-time range and specify which you would like to use as base for extraction. See **Figure 2** for more details.

**Figure 1. Peak list panel**
![](https://lukasz-migas.github.io/ORIGAMI/)
**![](images/panel_peaklist.png)**

**Figure 2. Extraction panel**

**![](images/panel_process_data_extraction.png)**