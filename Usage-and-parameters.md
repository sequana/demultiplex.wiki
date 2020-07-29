# Usage
## Overview

This pipeline demultiplex Illumina data given a sample sheet file that describe the experiments and a raw data directory given by a sequencer (bcl directory, for base-call library).

A Sample Sheet file contains your sequencing experimental design. It is required by Illumina sequencers so, you should have it and already be aware of what it contains. If not, you should ask your colleagues from the wetlab to provide this file. You should avoid written it yourself and instead use the Illumina tool IEM that will double check the index and their names. 

Demultiplexing your NGS data is easy as long as your sample sheet is correct. All you need is the location of your raw data, your sample sheet and then it is one-line command. This pipeline has a very simple sample cheet validator integrated but checks for only a few basic errors.

The demultiplexing may fail for various reasons and the final message may be useless or difficult to understand though. By experience, we know that 99% of the errors come from an erroneous sample sheet. 

There are lots of resources online. We provide this page: https://biomics.pasteur.fr/drylab/samplesheet.html that gives an example. Just note that although ending in **.csv** this is not a CSV file *per se*. This is a common source of errors when people load the sample sheet in office and end up with commas everywhere. 

## Basic usage

Once **sequana_demultiplex** is installed (as explained on the main page), you first need to  initialise the pipeline as follows:

    sequana_demultiplex --samplesheet SampleSheet.csv --bcl-directory raw_data_path --merging-strategy merge

then execute the pipeline:

    cd demultiplex
    srun -c 1 sh demultiplex.sh
    # or just type 'sh demultiplex.sh' locally

The option **--merging-strategy** is important. NextSeq sequencer users should merge the lanes. HiSeq users should not (in general). This strategy can be either 'merge' or 'none'. If you wish to merge several lanes (e.g 1 with 2 and 3 with 4), please contact us via the issue page. 


