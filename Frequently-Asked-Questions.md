<img src="https://raw.githubusercontent.com/vikshiv/mumemto/refs/heads/main/img/polaroid_tattoo.png" alt="logo" width="290" align="left" style="padding-right: 20px"/>
<div id="user-content-toc"><summary><h2>How do I run mumemto?</h2></summary></div>
 
To get started, pass in sequences as position arguments:
```sh
mumemto seq1.fa seq2.fa seq3.fa
```
This will find multi-MUMs across all sequences. These can be visualized with `mumemto viz`.

<div id="user-content-toc"><summary><h2>How do I visualize mumemto output?</h2></summary></div>
To visualize mumemto output, run `mumemto viz` with the output prefix:
```sh
mumemto viz -i <output-prefix> -o plot.png
```
Alternatively, an interactive plot can be generated with the `--interactive` flag.

## Does mumemto work for inter-species datasets?
Mumemto is optimized for intra-species datasets, where the sequences are closely related. Due to prefix-free parsing, closely related sequences (e.g. pangenomes) are memory efficient to compute. Inter-species datasets can be passed into mumemto, however it may be slower and more memory-intensive for large genomes (e.g. multiple mammalian genomes). This is not an issue for small, interspecific bacterial genome collections. 

## How can I cite mumemto?
If you use mumemto, please cite the preprint (final citation TBD), which can be found [here](https://www.biorxiv.org/content/10.1101/2025.01.05.631388v1).

## How do I find misassemblies with mumemto?
One way is to visually inspect the multi-MUM synteny plot. Large rearrangements (beyond what is expected from strucutral variation), inverted regions that correspond to contigs within a scaffolded assembly (see [[inversions|Subcommands#Inversions]]), large gaps in particular assemblies may indicate misassemblies.

## Can mumemto identify divergent sequences?
Partial multi-MUMs can be used to identify divergent sequences. Passing in partial multi-MUMs into the coverage module can identify sequences with significantly lower partial MUM coverage relative to the rest of the dataset (see [[coverage|Subcommands#Coverage]]). A more detailed approach to identifying subclusters of sequences is coming soon.

## What is the difference between MUMs and MEMs?
multi-MUMs (multiple Maximal Unique Matches) are matches that occur exactly once in each sequence. multi-MEMs (multiple Maximal Exact Matches) can occur multiple times in each sequence. Both must occur _at least once_ in each sequence. In contrast, partial multi-MUMs and multi-MEMs can occur in a subset of sequences. Mumemto can find any type of match by varying different parameters(see [[Command Line Parameters|Command-Line-Parameters]] for use cases).

## How do I interpret the synteny plots?
The synteny plots show matching regions between sequences. The x-axis represents genomic position, with each horizontal line representing an input sequence (defined by the order in `*.lengths`). Connected shaded regions indicate exact sequence matches or syntenics regions. Green regions are inverted. Large, empty regions generally indicate repetitive regions (where the "uniqueness" proprty of multi-MUMs is broken). However, gaps in individual sequences may indicate structural variations (i.e. indels) or unique regions. 

## What are collinear blocks?
Collinear blocks are consecutive multi-MUMs that appear in the same order across sequences. By default, the visualization module groups these into blocks to reduce rendering overhead. This can be disabled with the `--no-coll-block` flag (see [[Visualization|Subcommands#Visualization]]).

## Why is it called mumemto?
Mumemto is a reference to the excellent film Memento, by Christopher Nolan. Although we spell it "mumemto" (as in "MUM and MEM TOol"), it should be pronounced like memento, as in the film name. We hope this software name is memorable.

## Can I run mumemto on compressed input files?
Currently mumemto requires uncompressed FASTA files as input. Support for reading compressed files directly may be added in the future.

## Does mumemto support multi-threading?
No, mumemto currently does not support multi-threading. However, we recommend splitting assemblies by chromosomes if possible, which can subsequently be with parallel mumemto runs.


