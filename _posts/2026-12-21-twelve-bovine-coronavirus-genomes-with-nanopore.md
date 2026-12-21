---
title: "Twelve bovine coronavirus genomes, read on a pocket-sized sequencer"
description: "What I learned assembling 12 complete bovine coronavirus genomes from Oxford Nanopore MinION data, and where to find them on NCBI GenBank."
tags: [Nanopore, Coronavirus, Genome assembly, GenBank]
---

Between September 2021 and November 2022 I worked as a Senior Research Fellow at the National Institute of High Security Animal Diseases, on an NASF project on the epidemiology of coronaviruses and on antiviral therapeutics against them. My part of the work was turning raw sequencing data into complete viral genomes. Twelve of those genomes are now public on NCBI GenBank, and this post explains what they are and how they were made.

## Why bovine coronavirus

Bovine coronavirus (BCoV) is a betacoronavirus that causes diarrhoea in calves and respiratory disease in cattle. It is a close relative of human coronavirus OC43. Complete genomes from Indian isolates help us track how the virus varies between regions and over time, and give a baseline for diagnostics and for antiviral work.

## Why Oxford Nanopore

The Oxford Nanopore MinION is a sequencer about the size of a stapler that plugs into a laptop. It reads single DNA or RNA molecules as they pass through a protein pore and records the change in electrical current. Two things make it a good fit for viral genomes:

- **Long reads.** A single read can span thousands of bases, which makes it much easier to assemble a genome of about 31,000 bases without gaps.
- **Speed and portability.** Data streams out as the run progresses, so you can check coverage while the run is still going.

The trade-off is a higher per-read error rate than short-read platforms, so careful processing matters.

## From raw signal to a genome

The workflow, in broad strokes:

1. **Basecalling.** Convert the raw electrical signal into DNA sequence with Guppy.
2. **Quality control.** Check read lengths and quality, and remove reads that are too short or too poor to trust.
3. **Assembly and mapping.** Build the genome and map reads back to it, using tools such as SAMtools to inspect coverage across the whole genome.
4. **Checking and annotation.** Confirm that the main genes are intact (ORF1ab, spike, hemagglutinin-esterase, envelope, membrane and nucleocapsid) before submission.
5. **Submission.** Deposit each genome in GenBank with its isolate details.

## The twelve genomes

The final genomes are between 30,867 and 31,019 bases long. Ten come from 2021 isolates and two from 2022.

| Accession | Isolate | Length (bp) |
| --- | --- | --- |
| [OP820530.1](https://www.ncbi.nlm.nih.gov/nuccore/OP820530.1) | BCoV/IND/2021/F31 | 30,867 |
| [OP820531.1](https://www.ncbi.nlm.nih.gov/nuccore/OP820531.1) | BCoV/IND/2021/F85 | 30,870 |
| [OP820532.1](https://www.ncbi.nlm.nih.gov/nuccore/OP820532.1) | BCoV/IND/2021/F93 | 30,928 |
| [OP820533.1](https://www.ncbi.nlm.nih.gov/nuccore/OP820533.1) | BCoV/IND/2021/N156 | 30,955 |
| [OP820534.1](https://www.ncbi.nlm.nih.gov/nuccore/OP820534.1) | BCoV/IND/2021/N48 | 30,948 |
| [OP820535.1](https://www.ncbi.nlm.nih.gov/nuccore/OP820535.1) | BCoV/IND/2021/N55 | 31,014 |
| [OP820536.1](https://www.ncbi.nlm.nih.gov/nuccore/OP820536.1) | BCoV/IND/2021/N60 | 31,019 |
| [OP820537.1](https://www.ncbi.nlm.nih.gov/nuccore/OP820537.1) | BCoV/IND/2021/N61 | 31,014 |
| [OP820538.1](https://www.ncbi.nlm.nih.gov/nuccore/OP820538.1) | BCoV/IND/2021/N70 | 30,871 |
| [OP820539.1](https://www.ncbi.nlm.nih.gov/nuccore/OP820539.1) | BCoV/IND/2021/N77 | 30,875 |
| [OP820540.1](https://www.ncbi.nlm.nih.gov/nuccore/OP820540.1) | BCoV/IND/2022/N388 | 30,941 |
| [OP820541.1](https://www.ncbi.nlm.nih.gov/nuccore/OP820541.1) | BCoV/IND/2022/N471 | 30,938 |

Alongside these, the same work produced six ACE2 receptor sequences from sheep and water buffalo ([OP870035.1 – OP870040.1](https://www.ncbi.nlm.nih.gov/nuccore/OP870035.1,OP870036.1,OP870037.1,OP870038.1,OP870039.1,OP870040.1)). ACE2 is the receptor that SARS-CoV-2 uses to enter cells, so its sequence in livestock species is useful for asking which animals the virus could infect.

## What I would tell a student starting out

- **Look at coverage before you trust a genome.** A complete-looking sequence can hide stretches supported by only a handful of reads.
- **Keep your pipeline scripted.** Running the same steps on twelve samples by hand invites mistakes. A short shell or Python script makes every genome reproducible.
- **Annotate before you submit.** GenBank's checks will catch broken reading frames, but it is faster to catch them yourself.

If you use these genomes in your own work, or have questions about Nanopore sequencing of viruses, I would be glad to hear from you at [sachin.harle@mitwpu.edu.in](mailto:sachin.harle@mitwpu.edu.in).
