# Usage

A Sample Sheet file contains your sequencing experimental design. It is required by Illumina sequencers so, you should have it and already be aware of what it contains. If not, you should ask your colleagues from the wetlab to provide this file. You should avoid written it yourself and instead use the Illumina tool IEM that will double check the index and their names. 

Demultiplexing your NGS data is easy as long as your sample sheet is correct. All you need is the location of your raw data, your sample sheet and then it is one-line command.

The demultiplexing may fail for various reasons and the final message may be useless or difficult to understand though. By experience, we know that 99% of the errors come from an erroneous sample sheet. So, how it should be written ? 

There are lots of resources online. We provide this page: https://biomics.pasteur.fr/drylab/samplesheet.html that gives an example. Just note that altough ending in **.csv** this is not a CSV file per se. This is a common source of errors when people load the sample sheet in office and end up with commas everywhere. 

So, install sequana_demultiplex as explained on the main page, then initialise the pipeline as follows:

    sequana_demultiplex --samplesheet SampleSheet.csv --bcl-directory raw_data_path --merging-strategy merge

then execute the pipeline:

    cd demultiplex
    srun -c 1 sh demultiplex.sh
    # or just type 'sh demultiplex.sh' locally




