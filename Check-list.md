# check list

## the samplesheet
Before starting the pipeline, you can avoid most of the following errors by checking your input Sample sheet. With the newest version of the pipeline, this is check when initiation and creating the pipeline. Yet, you can do it yourself using this standalone application:

    sequana_check_samplesheet --input SampleSheet.csv

## the results

Once the pipeline has finished, just open the summary.html file and check out the images

First, you should look at the summary plot. This shows the determined and undetermined reads. If the proportion of undetermined is large (e.g.>20%), this may indicate a wrong index sequence in your samplesheet. Here is a goo run:

![hiseq_summary good one](https://github.com/sequana/sequana_fastqc/blob/master/doc/joss/summary_hiseq_good.png?raw=true)https://github.com/sequana/sequana_fastqc/blob/master/doc/joss/summary_hiseq_good.png?raw=true

This may also indicate a problem on a specific lane like in this example:

![hiseq bad lane](https://github.com/sequana/sequana_fastqc/blob/master/doc/joss/summary_hiseq_bad_lane.png?raw=true)
