## Installation

### Download and run BTyper3 using source file (macOS and Ubuntu)

1. To run BTyper3, please download and install the following dependencies, if necessary:
  
  <a href="https://www.python.org/downloads/">python3</a>
  
  <a href="https://biopython.org/wiki/Download">Biopython v. 1.7.4 and up (for python3)</a>
  
  <a href="https://pandas.pydata.org/pandas-docs/stable/install.html">Pandas (for python3)</a>
  
  <a href="https://numpy.org/">NumPy (for python3)</a>
  
  BLAST v. 2.9.0+ and up (ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/)
  
  <a href="https://github.com/ParBLiSS/FastANI">FastANI version 1.0 and up</a>
  
2. <a href="https://unix.stackexchange.com/questions/26047/how-to-correctly-add-a-path-to-path">Add BLAST+ to your path</a>, if necessary (to check if BLAST+ is in your path, try running ```makeblastdb -h``` and ```tblastn -h``` from your command line; you should get a help message for each command, with no error messages)

3. Optional: <a href="https://unix.stackexchange.com/questions/26047/how-to-correctly-add-a-path-to-path">Add fastANI to your path</a>, if necessary (to check if fastANI is in your path, try running ```fastANI -h``` from your command line; you should get a help message, with no error messages). Note that this step is optional; if you want to perform species and/or subspecies and/or pseudo-gene flow unit assignment using BTyper3, you can just use the ```--fastani_path``` argument and supply the path to the fastANI executable (```--fastani_path /path/to/fastANI```)
    
4. Download the BTyper3 source file, and store it in your directory of choice:

To download manually, click the following URL, and then click the "Download" button: "https://github.com/lmc297/BTyper3/blob/master/archive/btyper-3.2.0.tar.gz

Or with `wget`:
```
wget https://github.com/lmc297/BTyper3/raw/master/archive/btyper-3.2.0.tar.gz
```

5. Extract BTyper3 program/databases

```
tar -xzvf btyper-3.2.0.tar.gz
```

Note: to ensure that BTyper3 works correctly, make sure database directories (beginning with "seq_") remain in the same directory as the BTyper3 executable (stored as "btyper3").

6. To run BTyper, call python3 and supply the full path to the btyper3 executable:

```
python3 /path/to/executable/btyper3 [options...]
```

Note: In the examples below, BTyper3 commands are shown as ```btyper3 [options...]```. If you are calling BTyper3 from the source file, keep in mind that you may have to call python3 and supply the path to btyper3 to execute the program or related scripts: ```python3 btyper3 [options...]```.

7. Download the "species-only", "subspecies-only", "full" (i.e., both "species-only" and "subspecies-only"), "geneflow-only", or "typestrains-only" database(s) by running one or more of the following commands from your terminal; note that users who want to perform all ANI-based assignment methods implemented in BTyper3 (i.e., species, subspecies, pseudo-gene flow unit assignment, and type strain comparison) should download the "full", "geneflow-only", and "typestrains-only" databases (i.e., run command "A", command "D", AND command "E" below):

A. For the full database, which can be used to perform both species and subspecies assignment, but not pseudo-gene flow unit assignment or type strain comparison (needs about 102M disk space):

```
python3 build_btyper3_anib_db.py -db full
```

B. For species-only database, which can be used to perform species assignment (but not subspecies, pseudo-gene flow unit assignment, or type strain comparison; needs about 91M disk space):
```
python3 build_btyper3_anib_db.py -db species-only
```

C. For subspecies-only database, which can be used to perform subspecies assignment (but not species, pseudo-gene flow unit assignment, or type strain comparison; needs about 11M disk space):
```
python3 build_btyper3_anib_db.py -db subspecies-only
```

D. For geneflow-only database, which can be used to perform pseudo-gene flow unit assignment (but not species or subspecies assignment or type strain comparison; needs about 198M disk space):

```
python3 build_btyper3_anib_db.py -db geneflow-only
```

E. For the typestrains-only database, which can be used to compare a query genome to all *B. cereus* group species type strain genomes (but not species, subspecies, or pseudo-gene flow unit assignment; needs about 138M disk space):

After running any command, follow the instructions in your terminal.

8. Download the latest PubMLST database by running the following command from your terminal:

```
python3 download_pubmlst_latest.py
```

Note: In the examples below, BTyper3 commands are shown as ```btyper3 [options...]```. If you are calling BTyper3 from the source file, keep in mind that you may have to call python3 and supply the path to btyper3 to execute the program or related scripts: ```python3 btyper3 [options...]```.
