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

## Virtual 4C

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