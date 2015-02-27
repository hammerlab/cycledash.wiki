Next to the "Open Pileup Viewer" link, there are links to load data in IGV:
![igv link](https://cloud.githubusercontent.com/assets/98301/6420400/c04a0f3a-be93-11e4-996a-a6c49db5ca98.png)

When properly configured, these will load the VCF and BAM(s) for the current run in IGV and jump to the selected variant's locus.

There are a few things you need to do to make this work:

1. Install [IGV][] and run it. _IGV must be running for these links to work_.
2. Check the "Enable port" option in IGV's [advanced preferences][1].

The two links do slightly different things:

1. "Load at Locus": This loads the VCF and BAM(s) into IGV and jumps to the currently selected variant's locus.
2. "Jump": This jumps to the selected variant's locus in IGV without loading any data files.

If you're going to be looking at several variants in the same run, use "Load at Locus" first and then "Jump" for subsequent variants. "Jump" does less work and is significantly faster.

[igv]: http://www.broadinstitute.org/igv/home
[1]: http://www.broadinstitute.org/igv/Preferences#Advanced