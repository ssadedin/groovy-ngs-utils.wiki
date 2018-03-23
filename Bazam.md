# Bazam

**Note**: since we only just came up with the name “bazam", it’s actually just called “Pairs” currently. Expect a rename in the future!

## Build / Install

Just clone and use the self-bootstrapping gradle script. All you should need is a non-ancient version of Java:

```
git clone --recursive git@github.com:ssadedin/groovy-ngs-utils.git
cd groovy-ngs-utils
 ./gradlew clean jar
```
## Get Groovy

The easiest way is to use the one-liner to install [sdkman](http://sdkman.io/):

```
curl -s "https://get.sdkman.io" | bash
```

Make sure you source the initialisation script as instructed by SDKMan.

Then install groovy:
```
sdk install groovy 2.4.10
```

## Run

Now using the `gngstool` launcher script should work for most purposes.

## Simple Example

Let's get all the read pairs from a BAM File in interleaved FASTQ format:

```
./bin/gngstool Pairs -bam  test.bam  > tmp.fastq
```

## Using Filtering

You can add a filter to select which reads you want extracted. The filter is a groovy expression that is executed with 
a variable called "pair". The "pair" variable has attributes `r1` and `r2` which are [SAMRecord](https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/samtools/SAMRecord.html) objects, enabling you to access all the attributes of the reads. If the expression returns `true` then the read is emitted, otherwise it is dropped:

Get only the reads where the pair spans different chromosomes:

```
./bin/gngstool Pairs -f "pair.r1.referenceIndex != pair.r2.referenceIndex" -bam  test.bam > chimeric_reads.fastq
```
## Other Options

For greater performance, you can shard reads using `-s` which will cause only every n out of N reads to be 
emitted (specified in the form `-s n,N`).

You can supply a BED file to restrict regions that reads are harvested from with `-L` (note: both reads
of a pair are emitted if either one overlaps the regions at all). 

Use the `-namepos` option to cause reads to be emitted with modified read names that embed their original
positions in the source BAM file. This is useful if you want to track where reads came from after downstream
processing (for example, comparing two aligners, etc).

## Advanced Example

You can see an advanced example of Bazam being used in the STRetch pipeline:

https://github.com/Oshlack/STRetch/blob/feat-faster-bam-pipeline/pipelines/pipeline_stages.groovy#L101

Note that in this example it is invoked using a pure `java` command.

