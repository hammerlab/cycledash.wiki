Next to the "Open Pileup Viewer" link, there is a link to load data in IGV:
![igv link](https://cloud.githubusercontent.com/assets/98301/6420400/c04a0f3a-be93-11e4-996a-a6c49db5ca98.png)

When properly configured, these will load the VCF and BAM(s) for the current run in IGV and jump to the selected variant's locus.

There are a few things you need to do to make this work:

1. Install [IGV][] and run it. _IGV must be running for these links to work_.
2. Check the "Enable port" option in IGV's [advanced preferences][1].

[igv]: http://www.broadinstitute.org/igv/home
[1]: http://www.broadinstitute.org/igv/Preferences#Advanced