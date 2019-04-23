This page shows a full documentation on all the functions of this repository.
With the tools from this repository you can re-create the plots of Gothe et al. paper:

*Placeholder*

and also use them to analyze your own data!

Please note that the parameters to all tools are presented as 'options' and can be presented in any order. However, ALL of the input options need to be given (with a few exception, such as numerical parameters, that have default values).

# Functions:

## Gene metaplots:

This program creates a meta-plot of a gene based on the signals and regions given.
This program takes the following parameters:

- --nBins: Number of bins in which the meta-plot region (6Kbp) is going to be divided to average the signal. The original was set to 15.
- --tssExt: The size, in bp, of promoter regions. The original was set to 2Kbp.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.

  parser.add_option("", dest="nBins", type="int", metavar="INT", default=15, help=(""))
  parser.add_option("", dest="tssExt", type="int", metavar="INT", default=3000, help=(""))
  parser.add_option("--bamCount", dest="bamCount", type="int", metavar="INT", default=1000000, help=("The total number of reads in the BAM file containing the signal to plot."))
  parser.add_option("--aliasFileName", dest="aliasFileName", type="string", metavar="FILE", default=None, help=("File containing gene aliases."))
  parser.add_option("--genesFileName", dest="genesFileName", type="string", metavar="FILE", default=None, help=("A file containing the location of genes. In this particular case the format has to be ENCODE's refseq table."))
  parser.add_option("--expressionList", dest="expListFileName", type="string", metavar="FILE", default=None, help=("A plain text (tab-separated) file containing the genes in the first column and their expression in the second column."))
  parser.add_option("--bamFileName", dest="bamFileName", type="string", metavar="FILE", default=None, help=("A BAM file containing the signal in which the meta-plot will be calculated."))
  parser.add_option("--temp", dest="tempLocation", type="string", metavar="PATH", default=None, help=("Temporary location to aid in the execution."))
  parser.add_option("--outputFileName", dest="outputFileName", type="string", metavar="FILE", default=None, help=("Output file name."))


## Correlation between double strand breaks and genomic / epigenetic / regulatory features:

This program creates scatterplots and lineplots with the correlation of user-defined
features and DSBs. This program takes the following parameters:

- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.

  parser.add_option("--half-ext", dest="half_ext", type="int", metavar="INT", default=500, help=("Half the distance (in bp) from the middle of the feature to calculate the correlation."))
  parser.add_option("--regions", dest="feature_summit_file_name", type="string", metavar="FILE", default=None, help=("A file containing the regions in which the features will be centered at to calculate the correlation."))
  parser.add_option("--signal-label-list", dest="bam_names", type="string", metavar="NAME_1[,NAME_2,...,NAME_N]", default=None, help=("A comma-separated list of labels for each signal (features) to be plot."))
  parser.add_option("--signal-count-list", dest="bam_counts", type="string", metavar="INT_1[,INT_2,...,INT_N]", default=None, help=("A comma-separated list containing the total read count of each signal's (features's) BAM file."))
  parser.add_option("--signal-file-list", dest="bam_list", type="string", metavar="FILE_1[,FILE_2,...,FILE_N]", default=None, help=("A comma-separated list of BAM files for each signal (features) to be plot."))
  parser.add_option("--temp", dest="temp_location", type="string", metavar="PATH", default=None, help=("Temporary location to aid in the execution."))
  parser.add_option("--output-file", dest="output_file_name", type="string", metavar="FILE", default=None, help=("Output file name."))


## Heatmaps of genomic / epigenetic and regulatory features ordered by double strand break intensity:

This program creates a centered around the features given for the signal also given.
Furthermore, it sorts the heatmap in decreasing order by intensity of a given list (e.g. DSBs).
This program takes the following parameters:

- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.

  parser.add_option("--half-ext", dest="half_ext", type="int", metavar="INT", default=200, help=("Half the distance (in bp) from the middle of the feature to plot the heatmap."))
  parser.add_option("--regions", dest="feature_summit_file_name", type="string", metavar="FILE", default=None, help=("A bed file in which the final heatmap will be sorted by its SCORE column."))
  parser.add_option("--signal-file", dest="signal_file_name", type="string", metavar="FILE", default=None, help=("A BIGWIG file containing the signal in which to generate the heatmap."))
  parser.add_option("--signal-label", dest="signal_label", type="string", metavar="STRING", default=None, help=("A label which will be plotted with the heatmap of the signal."))
  parser.add_option("--temp", dest="temp_location", type="string", metavar="PATH", default=None, help=("Temporary location to aid in the execution."))
  parser.add_option("--output-file", dest="output_file_name", type="string", metavar="FILE", default=None, help=("Output file name."))


## Correlation between expression, double strand breaks and chromatin conformation:

This program calculates:
- Distances from a list of genes to their closest anchors.
- The expression of these genes.
- The proportion of double-strand breaks (DSBs) in these genes.
And plots pairwise (2D) correlation plots and a 3D triple correlation plot.
This program takes the following parameters:

- max-dist: The maximum distance a gene can be from its nearest loop anchor. You should set this to an integer twice as much as you expect in the final plot.
- alias-file: The alias file is given with the package and simply contains multiple collected aliases for the same gene.
- chrom-sizes: This is a tab-separated file containing the chromosome names and their lengths.
- genes-file: A bed file containing all genes in which the analysis will be based on.
- expression-file: It can be a tab-separated file containing the gene names and their expression; or a bam file in which the expression will be calculated.
- dsb-file: A bed or a bam file containing the double strand breaks' positions.
- distance-file: At the moment, the tool only supports loops called from HiCCUPS. CTCF annotation is not required but highly recommended as in Rao et al.'s file in the example bellow.
- temp-loc: A path in which the program will store all temporary files. It can be erased after the execution; however the program itself won't erase this path as it might be useful for troubleshooting.
- output-location: The output location in which the tables and figures will be created in.


## Double strand breaks behavior at chromatin loops:

This program replicates the CTCF-DSB plots present in the original paper.
This program takes the following parameters:

- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.
- placeholder: placeholder.

  parser.add_option("--region-type", dest="region_type", type="string", metavar="STRING", default=0, help=("The type of CTCF file generated. For all the options check our 'full documentation' page. This option is important to ensure a correct and fast analysis."))
  parser.add_option("--alias-file", dest="alias_file_name", type="string", metavar="FILE", default=None, help=("File containing gene aliases."))
  parser.add_option("--gene-file", dest="gene_file_name", type="string", metavar="FILE", default=None, help=("A simple BED file containing the location of genes."))
  parser.add_option("--ctcf-file", dest="ctcf_file_name", type="string", metavar="FILE", default=None, help=("A file containing the particular genes (or other elements) that overlapped a CTCF factor."))
  parser.add_option("--expression-file", dest="expression_file_name", type="string", metavar="FILE", default=None, help=("Placeholder."))
  parser.add_option("--dsb-file", dest="dsb_file_name", type="string", metavar="FILE", default=None, help=("A BAM file containing all the DSBs."))
  parser.add_option("--temp", dest="temp_location", type="string", metavar="PATH", default=None, help=("Temporary location to aid in the execution."))
  parser.add_option("--output-file", dest="output_file_name", type="string", metavar="FILE", default=None, help=("Output file name."))

# Common file types:

In this section we will describe in details common file types and how they should be presented.

## Alias file:

Placeholder.

## Chromosome sizes:

Placeholder.

## Bed files:

Placeholder.

## Bam files:

Placeholder.

## Bigwig files:

Placeholder.

## ENCODE's Refseq genes:

Placeholder.

# Further help, comments, questions and bug report

For further help, comments, questions and reporting any bug in the code, please send an email to the bioinformatician in charge of this repository: 

Dr. Eduardo Gade Gusmao
eduardogade@gmail.com

