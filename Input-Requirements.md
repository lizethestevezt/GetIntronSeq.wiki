# 📥 Input Requirements

This program accepts different types of annotation files and processes them to extract intron sequences.

## Supported Input File Types
- **GFF** (General Feature Format)
- **GFF3** (GFF version 3)
- **GTF** (Gene Transfer Format)

Each file must meet the following criteria:

## 📄 GFF / GFF3 / GTF Files

| Requirement                | Details                                                                 |
|:----------------------------|:-----------------------------------------------------------------------|
| **Mandatory Fields**        | Seqname, Source, Feature, Start, End, Score, Strand, Frame, Attributes |
| **Feature Type**            | Must contain `intron` features, or exon information from which introns can be inferred |
| **Attributes**              | Should include IDs or Parent relationships to track features         |
| **Sequence Region**         | If missing sequences, a corresponding FASTA file must be provided     |

---

## 📜 FASTA Files (if needed)

| Requirement                | Details                                                                 |
|:----------------------------|:-----------------------------------------------------------------------|
| **Header Format**           | `>sequence_id` (matching the IDs from your annotation file)             |
| **Sequence Lines**          | Preferably preprocessed (single-line per sequence)                     |
| **Preprocessing**           | If not preprocessed, the script will automatically format it for you   |

---

## 🚨 Important Notes
- If your input file lacks sequence information (e.g., GFF without embedded FASTA), you **must** provide a separate FASTA file.
- Annotation and FASTA files must have **consistent sequence names** (e.g., contig IDs must match exactly).
- Make sure your GFF/GFF3/GTF files are correctly formatted to avoid parsing errors.

---