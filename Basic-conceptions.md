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
Now, CoolBox support 8 kinds of tracks:

| Track Type  | CoolBox API | Description | 
| :---------: | :---------: | :---------: |
| XAxis | `coolbox.api.XAxis` | X axis of genome |
| Spacer | `coolbox.api.Spacer` | For add vertical space between two tracks |
| bigWig | `coolbox.api.BigWig` | Track of bigWig file |
| bedgraph | `coolbox.api.BedGraph` | Track of bedgraph file |
| BED | `coolbox.api.Bed` | Track of Bed file, for visualization genome annotation,like refSeq genes chromatin states. |
| TAD | `coolbox.api.TAD` | Track for show TAD(topologically associated domains) |
| Arcs | `coolbox.api.Arcs` | Show the chromosome interactions get from ChIA-PET or Hi-C data. |
| Cool | `coolbox.api.Cool` | Show the chromosome contact matrix from Hi-C data, accept [cooler](https://github.com/mirnylab/cooler)'s `.cool` format |
