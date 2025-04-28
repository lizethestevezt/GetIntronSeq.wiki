# 🚀 Usage Guide

Welcome! Here's how you can easily run **GetIntronSeq** to extract intron sequences from your files.

---

## 📄 Single File Processing

1. Run the main script:

```bash
python main_v0.2.py
```

2. Follow the prompts:

* Provide the path to your input file (**GFF**, **GFF3**, or **GTF**).
* If necessary, when prompted provide the path to the corresponding **FASTA** file.
* The script will handle file checking, sequence extraction, database creation, and output generation for you.

---

## 📁 Batch Processing (Multiple Files)

To process multiple input files at once:

```bash
python batch_processing.py
```

* Place all your **GFF/GFF3/GTF** files and corresponding **FASTA** files inside the input/ directory.
* The script will automatically process all files and save the results in the output/ directory.

---

## 📦 Output Files

Running the script(s) will generate:

- Preprocessed **FASTA** files  
  (e.g., `Dioscorea_dumetorum_contig1_preprocessed.fasta` if reformatting was needed)
- A compressed **ZIP archive** (`introns.zip`) containing individual FASTA files for each extracted intron.

---

## 🧩 Modules and Their Functions

| Module               | Function                                  | Description |
|----------------------|-------------------------------------------|-------------|
| `metadata.py`         | *(defines database schema)*              | Defines the structure of the SQLite database for storing introns. |
| `gff_processing.py`   | `make_introns_file(in_file, out_file)`    | Extracts intron information from a GFF/GFF3/GTF file and writes it to a new file. |
| `database.py`         | `create_database(introns_file)`          | Creates an in-memory SQLite database and loads it with intron data. |
| `fasta_processing.py` | `preprocess_fasta(fasta_file, out_file)`  | Reformats a FASTA file so each sequence is a single line. |
|                      | `is_fasta_preprocessed(fasta_file)`       | Checks if a FASTA file is already properly formatted. |
|                      | `add_sequences(engine, fasta_file)`       | Adds sequence data from a FASTA file into the database. |
| `output.py`           | `write_fastas_zip(engine, out_dir_name)`  | Writes intron sequences to individual FASTA files and compresses them into a ZIP archive. |
| `batch_processing.py` | `process_batch(input_dir, output_dir)`    | Processes all GFF/GFF3/GTF and FASTA file pairs in a specified input directory. |