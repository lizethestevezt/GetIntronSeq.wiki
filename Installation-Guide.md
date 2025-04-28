# 📋 Prerequisites

- **Python Version:** Python 3.8 or higher

> **Required Libraries:**
> - `gffutils`
> - `sqlalchemy`
> - `zipfile`
> - `logging`

---

# ⚙️ Installation Steps

1. **Clone the repository:**

   First, clone the repository to your local machine and navigate into the project directory:

   ```bash
   git clone https://github.com/yourusername/GetIntronSeq.git
   cd GetIntronSeq

> Replace yourusername with your GitHub username if you forked the repository.

2. **Install the required Python libraries:**
   
   It's recommended to use a virtual environment (optional but good practice):
   
   ```bash
   python -m venv env
   source env/bin/activate  # On MacOS/Linux
   env\Scripts\activate     # On Windows

   Then install the required packages:
   ```bash
   pip install gffutils sqlalchemy

> **Note:** zipfile and logging are part of the Python Standard Library, so no need to install them manually.

3. **Verify the installation:**

   Check that the main script runs and shows the help message:
   
   ```bash
   python main_v0.2.py --help

   If you see the available options and usage instructions, everything is installed correctly!