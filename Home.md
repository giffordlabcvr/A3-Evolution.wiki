Welcome to the A3-Evolution wiki!

# A3-Evolution

Comparative evolutionary analysis of APOBEC3 genes  
[Download](https://github.com/giffordlabcvr/A3-Evolution/zipball/master) | [View on GitHub](https://github.com/giffordlabcvr/A3-Evolution)

---

### Description

This [GitHub](https://github.com/) repository contains data and program logic supporting comparative and phylogenetic investigations of [APOBEC3](https://pfam.xfam.org/family/APOBEC3) evolution. This resource was generated as part of a collaborative investigation by [Kei Sato](https://twitter.com/systemsvirology?lang=en), [Jumpei Ito](https://twitter.com/jampei2), and [Rob Gifford](https://twitter.com/Paleovirologist).

---

### Nomenclature

A3 genes contain conserved regions called **Z-domains**. Z-domains can be used to group A3 genes into classes, as follows: there are three distinct types of Z-domain, labeled Z1-Z3, and A3 genes are modular in nature, consisting of either a single Z domain (Z1, Z2, or Z3) or some combination of two Z domains (e.g., Z2 and Z3). In the [proposed nomenclature](https://jvi.asm.org/content/83/2/494) for A3 genes, they are labeled accordingly (e.g., A3Z2-A3Z3).

In some genomes, one or more of the three Z domains has been duplicated. In this case, duplicates are distinguished by adding lowercase letters (a, b, c, etc), labeling each duplicate alphabetically, proceeding in a 5' to 3' direction.

---

### Sequence data

The sequence data in this project have been organized into the following **sources**:

- **ncbi-refseqs**: mRNA [reference sequences](https://github.com/giffordlabcvr/A3-Evolution/blob/master/tabular/a3-side-data.tsv) for A3 genes from distinct species. These [XML-formatted files](https://github.com/giffordlabcvr/A3-Evolution/tree/master/sources/ncbi-refseqs) are downloaded directly from [NCBI](https://www.ncbi.nlm.nih.gov/genbank/) using a GLUE module (see [here](https://github.com/giffordlabcvr/A3-Evolution/blob/master/modules/a3gNcbiImporterReferences.xml)) and are uniquely identified within this project by their [GenBank accession numbers](https://www.ncbi.nlm.nih.gov/Sequin/acc.html).
  
- **fasta-curated**: A non-redundant set of [loci](https://github.com/giffordlabcvr/A3-Evolution/blob/master/tabular/efv-side-data.tsv) disclosing similarity to A3 Z-domains. These [FASTA sequences](https://github.com/giffordlabcvr/A3-Evolution/tree/master/sources/fasta-curated) have been curated via systematic screening of whole genome sequence (WGS) assemblies using the [DIGS tool](https://giffordlabcvr.github.io/DIGS-tool/). Sequences in this source have unique IDs based on arbitrary numbering.
  
- **fasta-refseqs**: Reference sequences of A3 genes not included in NCBI (e.g., pseudogenes).

---

### Sequence-associated data

Sequences included in this project are linked to auxiliary data in tabular format, which includes:

1. [Sequence-associated metadata](https://github.com/giffordlabcvr/A3-Evolution/blob/master/tabular/a3-side-data.tsv) for the reference mRNA sequences in **ncbi-refseqs**.
2. Locus data for the sequences in **fasta-curated**.

---

### Multiple sequence alignments (MSAs)

Several distinct categories of MSA are included in this project, each representing a distinct taxonomic level.

1. **Tip** MSAs: Alignments of A3 alleles from a single species (mRNAs)
2. [**Internal**](https://github.com/giffordlabcvr/A3-Evolution/tree/master/alignments/internal) MSAs: A3 genes (mRNAs) and A3 gene loci (genomic DNA)
3. [**Root**](https://github.com/giffordlabcvr/A3-Evolution/tree/master/alignments/root) MSA capturing homology between distinct A3 genes

---

### Scripts

Scripts used in the analysis can be found [here](https://github.com/giffordlabcvr/A3-Evolution/tree/master/scripts).

---

### Contributors

- Jumpei Ito ([jampei0513@yahoo.co.jp](mailto:jampei0513@yahoo.co.jp))
- Robert J. Gifford ([robert.gifford@glasgow.ac.uk](mailto:robert.gifford@glasgow.ac.uk))
- Kei Sato

---

### Related Publications

- **Ito J, Gifford RJ, and Kei Sato** (2019)  
  Retroviruses drive the rapid evolution of mammalian APOBEC3 genes.  
  *PNAS* [view](https://www.pnas.org/content/early/2019/12/11/1914183116)

- **Zhu H, Dennis T, Hughes J, and RJ Gifford** (2018)  
  Database-integrated genome screening (DIGS): exploring genomes heuristically using sequence similarity search tools and a relational database.  
  [preprint](https://www.biorxiv.org/content/early/2018/04/25/246835)

---

### License

This project is licensed under the [GNU Affero General Public License v. 3.0](https://www.gnu.org/licenses/agpl-3.0.en.html).
