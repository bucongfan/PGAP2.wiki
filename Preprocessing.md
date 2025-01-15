The **preprocessing step** of PGAP2 is designed to **initially assess the quality of genomes**, ensuring the high quality of pangenome results, and includes visualization. This step typically includes checks such as verifying genome completeness, identifying potential contamination, and evaluating gene annotations. By performing these initial assessments, PGAP2 ensures that only high-quality data is used in subsequent analysis, leading to more accurate and reliable pangenome results.

# Quick start
```bash
pgap2 prep --indir your.input_file.dir --outdir .
```

# Parameters
```bash
usage: main.py prep [-h] --indir INDIR [--outdir OUTDIR] [--dup_id DUP_ID] [--orth_id ORTH_ID] [--para_id PARA_ID]
                    [--min_falen MIN_FALEN] [--accurate] [--LD LD] [--AS AS] [--AL AL] [--evalue EVALUE]
                    [--aligner {diamond,blast}] [--clust_method {cdhit,mmseqs2}] [--marker MARKER]
                    [--ani_thre ANI_THRE] [--annot] [--retrieve] [--gcode GCODE] [--nodraw] [--single_file]
                    [--verbose] [--debug] [--disable] [--threads THREADS]

options:
  -h, --help            show this help message and exit
  --indir INDIR, -i INDIR
                        Input file contained, same prefix seems as the same strain. (default: None)
  --outdir OUTDIR, -o OUTDIR
                        Output directory (default: .)
  --dup_id DUP_ID       The maximum identity between the most recent duplication envent. (default: 0.99)
  --orth_id ORTH_ID     The maximum identity between the most similar panclusters, 0 means automatic selection.
                        (default: 0.98)
  --para_id PARA_ID     Use this identity as the paralogous identity, 0 means automatic selection. (default: 0.7)
  --min_falen MIN_FALEN, -l MIN_FALEN
                        protein length of throw_away_sequences, at least 11 (default: 20)
  --accurate, -a        Apply bidirection check for paralogous gene partition. (default: False)
  --LD LD               Minimum gene length difference proportion between two genes. (default: 0.6)
  --AS AS               Coverage for the shorter sequence. (default: 0.6)
  --AL AL               Coverage for the longer sequence. (default: 0.6)
  --evalue EVALUE       The evalue of aligner. (default: 1e-05)
  --aligner {diamond,blast}
                        The aligner used to pairwise alignment. (default: diamond)
  --clust_method {cdhit,mmseqs2}
                        The method used to cluster the genes. (default: cdhit)
  --marker MARKER       Assigned darb or outlier strain used to filter the input. See detail in marker.cfg in the
                        main path (default: None)
  --ani_thre ANI_THRE   Expect ani threshold (default: 95)
  --annot               Discard original annotation, and re-annote the genome privately using prodigal (default:
                        False)
  --retrieve            Retrieving gene that may lost with annotations (default: False)
  --gcode GCODE         The genetic code of your species. Default is [11] (bacteria). (default: 11)
  --nodraw              Only output flat file, but no drawing plot (default: False)
  --single_file, -s     Output each vector plot as a single file (default: False)
  --verbose, -V         Verbose output (default: False)
  --debug, -D           Debug mode. Note: very verbose (default: False)
  --disable             Disable progress bar (default: False)
  --threads THREADS, -t THREADS
                        threads used in parallel (default: 8)
```

# Output files
1. preprocess.stat.tsv

| Column | Column name | Example | Description |
| --- | --- | --- | --- |
| 1 | strain | EC01 | Prefix of strain name |
| 2 | congtig_num | 1 | Contig number in your genome |
| 3 | total_gene_num | 4251 | Total gene number used in this analysis |
| 4 | gene_incomplete | 47 | DIscarded gene |
| 5 | half_core | 2379 | <font style="color:rgb(42, 43, 46);">The number of genes present in more than half the strains</font> |
| 6 | single_cloud | 48 | <font style="color:rgb(42, 43, 46);">The number of genes only occurs in this strain</font> |
| 7 | falen | 4641652 | Genome length |
| 8 | ATCG | 1142742|1141382|1180091|1177437 | Base count of A,T,C and G |
| 9 | ani | 98.3567 | Average Nucleotide Identity compared with darb strain |
| 10 | is_darb | 0 | Boolean to indicate whether it is a representative strain |
| 11 | is_outlier_ani | 0 | Boolean to indicate whether it is a outlier strain based on ANI value |
| 12 | is_outlier_gene | 0 | Boolean to indicate whether it is a outlier strain based on single cloud gene number |




2. total.involved_annot.tsv

| Column | Column name | Example | Description |
| --- | --- | --- | --- |
| 1 | Gene_index | 0:0:0 | Strain_index:Contig_index:Gene_index |
| 2 | Strain | EC01 | Prefix of strain name |
| 3 | Contig | NC_000913.3 | Contig name |
| 4 | Location | \[189:255\](+) | Gene location |
| 5 | Length | 21 | Gene nucleotide length |
| 6 | Gene_ID | 1_1_1 | Gene ID extract from given annotation |
| 7 | Gene_name | thrL | Gene name extract from given annotation |
| 8 | Product_name | thr operon leader peptide | Product name extract from given annotation |
| 9 | Nucleotide_sequence | ATGAAACGCATTAGCACCACCATTACCACCACCATCACCATTACCACAGGTAACGGTGCGGGCTGA | Sequence extract from given genome |
| 10 | Protein_sequence | MKRISTTITTTITITTGNGAG | Protein sequence translate from genome with coresponding genetic code |


3. total.involved_prot.fa: All protein sequence involved in this analysis.
4. diamond.tsv: Alignment result.
5. diamond.filtered.result: Filtered alignment result
6. preprocess.gene_code.csv: Coden usage of Stard code and End code. <Stard code|End code: gene count>
7. preprocess.pkl: Binary file for quick re-start this analysis. 
8. preprocess_results.html: Interactive HTML file for visualizing all output file.

![Interactive visualization result](https://cdn.nlark.com/yuque/0/2025/png/40750871/1736922524760-741735b5-c250-496c-97b3-5ea6de0baf73.png)

9. pgap2.preprocess.pdf: corresponding vector plot

![vector result](https://cdn.nlark.com/yuque/0/2025/png/40750871/1736922659902-e49d7c01-4c91-4b28-8a16-d9006a6f03a1.png)

10. preprocess.log:  Running log

# Techniques
1. If PGAP2 determines that the necessary parameters and inputs have not changed, `preprocess.pkl` will be reused. This saves I/O and alignment time. The `preprocess.pkl` file is shared between the **prep** and **main** modules. The parameters that determine whether the validation passes include:
    1. related parameters
        1. orth_id
        2. para_id
        3. dup_id
        4. accurate
        5. falen
        6. annot
        7. retrieve
        8. evalue
        9. aligner
        10. clust_method
        11. LD
        12. AS
        13. AL
    2. strain information
2. Add the `--single_file` or `-s` parameter to output vector graphics as individual files one by one, instead of combining them into a single composite image.

