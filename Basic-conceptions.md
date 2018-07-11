CoolBox draws on the API design of ggplot2, the idea of "Grammar of Graphics". In CoolBox you can compose tracks and features together to a complex object with "+" operator, just like in ggplot2. This allows us to create our own genome browser object easily and flexibly.

There are 6 kinds of basic graphic elements defined in the CoolBox API:
+ Track
+ Feature
+ Coverage
+ Frame
+ Widgets Panel
+ Browser

## Track
Track is the most basic element in CoolBox API. Track is used to represent a object which is associated with a chromosome interval. 
Now, CoolBox support fllowing tracks:

| Track Type  | CoolBox API | Description | 
| :---------: | :---------: | :---------: |
| XAxis | `coolbox.api.XAxis` | X axis of genome. |
| Spacer | `coolbox.api.Spacer` | For add vertical space between two tracks. |
| bigWig | `coolbox.api.BigWig` | Track of bigWig file. |
| bedgraph | `coolbox.api.BedGraph` | Track of bedgraph file. |
| BED | `coolbox.api.Bed` | Track of Bed file, for visualization genome annotation,like refSeq genes chromatin states. |
| TAD | `coolbox.api.TAD` | Track for show TAD(topologically associated domains). |
| Arcs | `coolbox.api.Arcs` | Show the chromosome interactions get from ChIA-PET or Hi-C data. |
| Cool | `coolbox.api.Cool` | Show the chromosome contact matrix from Hi-C data, accept [cooler](https://github.com/mirnylab/cooler)'s `.cool` format. |
| HicCompare | `coolbox.api.HicCompare` | Two HiC data on each half triangular matrix, for compare them  conveniently. |  

You can create them by instantiation the classes in the `coolbox.api`. For example, create a XAxis track:
``` Python
>>> from coolbox.api import XAxis
>>> xaxis = XAxis()
```
Create a bigWig track:
``` Python
>>> from coolbox.api import BigWig
>>> bw = BigWig("path/to/bigwig")
```
### Properties
All track's properties(feature) which directly associate with it's appearance are stored in a dictionary `self.properties`. This dictionary is the bridge between the API and plotting system. But modify it directly is not recommanded, you should use the `Feature` object to modify the features of track, 
see [Feature](https://github.com/Nanguage/CoolBox/wiki/Basic-conceptions#feature) section.

## Frame

Then, the upper level graphic element is `Frame`, which means a stack of tracks. Frame object can be
construct by `+` operation between tracks. For example:

``` Python
>>> frame = XAxis() + BigWig("/path/to/bigwig")
```

Here, we have constucted an frame contain two tracks: a xaxis track and a bigwig track.

In the Frame level, you can draw the figure by call the `.plot` method, it takes three required parameters:
`chrom`, `start` and `end`, which denote a region of genome. For example:

``` Python
>>> frame.plot("chr1", 1000000, 2000000)
```

It will draw the frame under the genome region 'chr1:1000000-2000000', and return a `matplotlib.figure.Figure` object. Actually, you can even use a single expression to create a very complex frame object, which contain many tracks, features and coverages. In most situation CoolBox will determine the operational priority correctlly. For example:

``` Python
frame = XAxis() +\
        Cool("data/K562_MbolI_5kb.cool") + MinValue(1e-1) +\
        Arcs("data/preprocessed/K562_MbolI_looplist.arcs") + Inverted() +\
        Spacer(1) +\
        Bed("data/preprocessed/K562_chromHMM.sorted.bed", display="collapsed") + TrackHeight(0.6) +\
        Spacer(1) +\
        Bed("data/preprocessed/refGene.sorted.bed") + TrackHeight(10) +\
        Spacer(1) +\
        BigWig("data/K562_chiapet.bigWig") + Color("#ff9c9c") +\
        Arcs("data/preprocessed/K562_chiapet_interaction.arcs") + Inverted() +\
        BigWig("data/K562_H3K27ac.bigWig")  + Color("#fcbe07") + Title("H3K27ac") +\
        BigWig("data/K562_H3K27me3.bigWig") + Color("#fcbe07") + Title("H3K27me3") +\
        BigWig("data/K562_H3K4me3.bigWig")  + Color("#fcbe07") + Title("H3K4me3") +\
        BigWig("data/K562_RNASeq.bigWig") + Color("#287f2f") +\
        XAxis()
```

## Feature
