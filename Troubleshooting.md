# 🛠️ Troubleshooting

Having issues running **GetIntronSeq**? Here’s a list of common problems and their solutions!

---

## ❓ Common Problems & Solutions

### 1. "File format not recognized"
- **Problem:** The input file is not in GFF, GFF3, or GTF format.
- **Solution:** Double-check that your file is properly formatted. Only GFF, GFF3, and GTF are supported.

---

### 2. "No intron features found"
- **Problem:** Your input file does not contain any intron annotations.
- **Solution:** 
  - Ensure that introns are explicitly annotated in your file.
  - If only exons are present, the program attempts to infer introns, but the input must still be complete and properly linked (e.g., using `Parent` attributes).

---

### 3. "FASTA file required"
- **Problem:** The input file does not contain embedded sequence data.
- **Solution:** Provide a corresponding FASTA file when prompted.

---

### 4. "Sequence ID mismatch between GFF and FASTA"
- **Problem:** The sequence IDs (contigs/chromosomes) in the annotation file don't match those in the FASTA file.
- **Solution:** 
  - Check that all sequence IDs are identical between the files.
  - No extra spaces, no missing IDs, exact matches are required.

---

### 5. "Database creation error"
- **Problem:** There was a failure during the database building step.
- **Solution:** 
  - Validate your input file's syntax.
  - Try preprocessing your FASTA file if sequences are broken across multiple lines.

---

## 🧹 Quick Checklist
✅ GFF/GFF3/GTF input properly formatted  
✅ Introns or exon relationships present  
✅ Sequence IDs match between annotation and FASTA  
✅ Python libraries (`gffutils`, `sqlalchemy`, etc.) installed  
✅ Python 3.8 or higher

---

## 📫 Still Having Problems?
If your issue isn't listed here:
- Check the [Issues](https://github.com/yourusername/GetIntronSeq/issues) page and see if someone else has reported it.
- Open a new issue with:
  - A description of the error
  - The command you used
  - A small example of your input file (if possible)

We're happy to help!

---