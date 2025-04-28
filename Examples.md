# 🧪 Examples

Here are some practical examples to help you use **GetIntronSeq** effectively.

---

## 📄 Single File Processing Example

Let's say you have a file called `example.gff3`.

1. Open your terminal.
2. Run the main script:

```bash
python main_v0.2.py
```
3. When prompted, enter the path to your input file:
```bash
Path to input file: /path/to/example.gff3
```
4. If the GFF3 file doesn’t contain sequence information, you will be asked to provide a corresponding FASTA file:
```bash
Path to corresponding FASTA file: /path/to/example.fasta
```

5. The program will:
* Detect the file format.
* Process the intron information.
* Create a database.
* Generate an output ZIP archive containing intron sequences.

🎯 Result: A file like `introns.zip` containing the extracted intron sequences in FASTA format.

---

## 📂 Batch Processing Example

Suppose you have multiple files in a folder:

```bash
input_directory/
├── sample1.gff
├── sample1.fasta
├── sample2.gtf
├── sample2.fasta
```

1. Make sure all your GFF, GTF, or GFF3 files and their corresponding FASTA files are placed in your **input** directory.

2. Run the batch processing script:

```bash
python batch_processing.py
```

3. The program will automatically:
* Detect and match files.
* Process each file pair.
* Generate output files in the **output** directory.

🎯 Result: A set of ZIP archives, each containing the intron sequences for each input file.