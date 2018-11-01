`BigWig` and `BedGraph` tracks is for visualize
the [bigWig file](https://genome.ucsc.edu/goldenpath/help/bigWig.html)
and [bedgraph file](https://genome.ucsc.edu/goldenpath/help/bedgraph.html).
The information of these two format is almost same, but bigWig is compressed.

## BigWig

`BigWig` is the most common track. It take an required argument, the path to the bigWig file.
Like:

```
bw1 = BigWig("data/K562_H3K27me3.bigWig")
```

### Features

#### Style

There are three kinds of style: fill, line, points.
And for line and points, the point or line size can be specified.
You can set the style using init argument or `coolbox.api.HistStyle` object.

Examples:

1\. Fill style(Default):
![](./img/bigwig/ex1.png)

2\. Line style:
![](./img/bigwig/ex2.png)

3\. Points style:
![](./img/bigwig/ex3.png)


### A/B Compartment

`ABCompartment` track is a special kind of `BigWig` track.
It's negative and positive part has different color.

## BedGraph

Same to bigWig, suggest using bigWig format.
You can convert bedgraph to bigWig, using
[this tool](https://www.encodeproject.org/software/bedgraphtobigwig/).
