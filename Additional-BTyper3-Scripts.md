### build_btyper3_anib_db.py

* **Purpose:** download database(s) to be used for species and/or subspecies and/or pseudo-gene flow unit assignment and/or type strain comparison (```--ani_species True``` and/or ```--ani_subspecies True``` and/or `--ani_geneflow True` and/or `--ani_typestrains True`); must be run before performing species and/or subspecies and/or pseudo-gene flow unit assignment and/or type strain comparison

```
usage: build_btyper3_ani_db.py -db [full, species-only, subspecies-only, geneflow-only, typestrains-only]

optional arguments:
  -h, --help            show this help message and exit
  -db [DATABASE], --database [DATABASE]
                        Optional argument; Specify the ANI database to
                        download for use with FastANI (--ani_species True
                        and/or --ani_subspecies True and/or --ani_geneflow
                        True and/or --ani_typestrains True options): full,
                        species-only, subspecies-only, geneflow-only,
                        typestrains-only; full for 102M database with medoid
                        genomes of 18 Bacillus cereus group genomospecies,
                        plus 2 subspecies genomes (used with --ani_species
                        True and --ani_subspecies True); species-only for 91M
                        database with medoid genomes of 18 Bacillus cereus
                        group genomospecies (subspecies genomes are not
                        downloaded; used with --ani_species True and
                        --ani_subspecies False); subspecies-only for 11M
                        database with 2 subspecies genomes (genomospecies
                        genomes are not downloaded; used with --ani_species
                        False and --ani_subspecies True); geneflow-only for
                        the 198M database with 37 genomes (used for pseudo-
                        gene flow unit assignment with --ani_geneflow True);
                        typestrains-only for the 138M database with 26 genomes
                        (used for ANI-based type strain comparison via
                        --ani_typestrains True); default = full

```
Users will then be prompted in the terminal to type "yes" and press ENTER to confirm the download.

For help, type ```build_btyper3_anib_db.py -h``` or ```build_btyper3_anib_db.py --help```

### download_pubmlst_latest.py

* **Purpose:** download latest PubMLST database for *Bacillus cereus* to be used for *in silico* seven-gene MLST (```--mlst True```); must be run before performing MLST (or, alternatively, set ```--download_mlst_latest True``` when running ```btyper3```)

```
usage: build_btyper3_ani_db.py

optional arguments:
  -h, --help  show this help message and exit
```
