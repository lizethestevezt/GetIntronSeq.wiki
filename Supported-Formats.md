# 📂 Supported File Formats

GetIntronSeq currently supports the following input file formats:

## Input Formats

| Format | Description | Notes |
|:------|:-------------|:------|
| **GFF** (.gff) | General Feature Format | Standard for genomic features. |
| **GFF3** (.gff3) | General Feature Format version 3 | Updated, more structured format. |
| **GTF** (.gtf) | Gene Transfer Format | Similar to GFF2, widely used for gene annotations. |

---

## Special Note
- All formats are expected to be **properly formatted** according to their respective specifications.
---

## FASTA Files

If your input annotation files do **not** contain sequence information:
- You will be prompted to provide a corresponding **FASTA (.fasta, .fa)** file.
- The FASTA file should contain the full genomic sequences referenced in your annotation files.

---

## 🚧 Future Expansion

Planned future support includes:
- **Compressed files** (.gz)

---

✅ Make sure your files are clean and standardized to ensure smooth processing!