# Fact Checking with DBpedia

Mini-project for *Foundations of Knowledge Graphs* (FoKG 2026). Team name in GERBIL: **TEAM-X**

The notebook gives every claim in the test file a score between 0 (false) and 1 (true).

## How to run it

You need Python. We used version 3.14.

**1. Download the project**

```bash
git clone https://github.com/Abdullah9747/MiniProject-Knowledge-Graphs.git
cd MiniProject-Knowledge-Graphs
```

**2. Install the libraries**

On macOS or Linux:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

On Windows:

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

**3. Run the notebook**

- **In VS Code:** open `src/main.ipynb`, choose the `venv` kernel and click **Run All**.
- **In the browser:** run `pip install notebook`, then `jupyter notebook src/main.ipynb`. In the menu, choose **Run > Run All Cells**.

It takes less than a minute. After the installation you don't need internet, because all DBpedia answers are saved in `data/dbpedia_cache.json`.

**4. Check the result**

The last cell should print `facts in file: 327`. The scores are in `result_dbpedia.ttl` in the project folder. This is the file to upload to GERBIL.
