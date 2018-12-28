Hi-C related tracks.

## Cool

`Cool` track is for the
[cooler](https://github.com/mirnylab/cooler) format Hi-C matrix
data visualization.

### Style

There are three kinds of Hi-C matrix display style: `matrix`, `triangular` and `window`.

examples:

1. matrix style

![](./img/hic/style_matrix.png)

2. triangular style (default)

![](./img/hic/style_triangular.png)

3. window style

![](./img/hic/style_window.png)

The matrix style can setting via `style` argument when construct the track,
or the ggplot like API, for example:

``` Python
>>> cool = Cool("path/to/your/sample.cool", style="matrix")
>>> cool = Cool("path/to/your/sample.cool") + Style("matrix")
```

### Multi-resolution matrix

Cooler file support multi-resolution interaction matrix storage,
this feature allow us take appropriate resolution matrix data
depending on the corresponding genome region size.

The multi-resolution cooler file is suggested, you can use 
[`cooler zoomify`](https://cooler.readthedocs.io/en/latest/cli.html#cooler-zoomify)
command to create multi-resolution cooler file
from a single resolution cooler file.

## DotHiC

Same to `Cool`,
but for [`.hic`](https://github.com/aidenlab/juicer/wiki/Data#hic-files) file format.

## HicCompare

`HicCompare` track is for visualize the comparision of two Hi-C matrix.
It will plot two interaction matrix at the same time with different color,
and display it with matrix style.

It constructed using two Cool track instance.

example:

![](./img/hic/hiccompare.png)

## TADs

Track for visualize Topologically associating domains(TADs).

### Input file format

TAD track take in a BED6 format, columns: `chrom, start, end, name, score, strand`. For example:

```
chr1    3960000 4680000 .       8.04021452320738        .
chr1    4680000 6040000 .       9.289853575616824       .
chr1    6760000 7720000 .       8.845406320476375       .
chr1    8040000 8400000 .       7.784493363890497       .
chr1    8400000 8920000 .       8.326231105461337       .
chr1    9160000 9680000 .       7.956443786905575       .
chr1    9800000 9920000 .       5.815968170886787       .
chr1    9920000 10560000        .       8.585236142943076       .
...
```

### example

![TADs Track](./img/hic/TADs.png)

In fact, for better observe the TADs calling result within Hi-C matrix context, visualize it with a Hi-C matrix together is a better choice.
See [TAD Coverage](./Coverages#TADCoverage).

## Virtual4C

We can simulate the
[4C](https://epigenie.com/epigenetics-research-methods-and-technology/chromatin-analysis/chromatin-conformation-analysis-3c-techniques/circularized-chromosome-conformation-capture-4c/)
(one-vs-all) data from Hi-C (all-to-all) data using the `Virtual4C` track.

#### Example:

```Python
from coolbox.api import *

example_cool = "./data/cool/THP.cool"

cool_track = Cool(example_cool, style="matrix")

loci = ["chr2:27300000-27300000","chr2:30360000-30360000","chr2:35000000-35000000",]

frame = XAxis() + cool_track + Spacer(0.5)
for l in loci:
    track = Virtual4C(cool_track, l, bin_width=5) + MinValue(0) + Title("Virtual 4C")
    track +=  MaxValue(0.005)
    frame += track
frame *= Vlines(loci)

bsr = Browser(frame)
```

![example_v4c](./img/hic/v4c.png)