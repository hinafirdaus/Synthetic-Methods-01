# Movie Recommendation System (Google Colab Edition)

A hands-on intro notebook for working with movie ratings data.
This repo contains:

```
├─ movie_recs.ipynb   # Jupyter notebook (Python)
├─ movies.csv         # Movie metadata
├─ ratings.csv        # User ratings
```

> You’ll run the notebook on **Google Colab**. Please download **all three files**.

---

## 1) What is Google Colab (quickly)

* **Colab = Jupyter in the browser**, hosted by Google.
* Free CPU; optional **GPU/TPU** (Runtime → Change runtime type).
* The VM’s disk is **temporary**. To persist files, **mount Google Drive** or re-upload.
* Install packages with `pip` inside a cell (e.g., `!pip install pandas`).

---

## 2) Open the notebook in Google Colab

**Option A — From GitHub URL (easiest)**

1. Go to [Google Colab](https://colab.research.google.com/).
2. **File → Open notebook → GitHub tab**.
3. Paste this repo URL, select `movie_recs.ipynb`, click **Open**.

**Option B — Upload the .ipynb**

1. Download `movie_recs.ipynb` from GitHub to your computer.
2. In Colab: **File → Upload notebook** → choose the file.

---

## 3) Get the CSVs into Colab

Pick **one** method.

### Method 1: Upload via the Colab file browser (simple)

1. In the left sidebar, click the **folder** icon.
2. Click **Upload** and select `movies.csv` and `ratings.csv`.
3. They’ll appear at `/content/movies.csv` and `/content/ratings.csv`.

**Read with pandas:**

```python
import pandas as pd
movies = pd.read_csv("/content/movies.csv")
ratings = pd.read_csv("/content/ratings.csv")
```

### Method 2: Mount your Google Drive (persists across sessions)

1. In a code cell:

```python
from google.colab import drive
drive.mount('/content/drive')
```

2. Authorize when prompted. Upload the CSVs into a Drive folder (e.g., `MyDrive/colab_data/`).
3. Read with pandas:

```python
import pandas as pd
movies = pd.read_csv("/content/drive/MyDrive/colab_data/movies.csv")
ratings = pd.read_csv("/content/drive/MyDrive/colab_data/ratings.csv")
```

### Method 3: Programmatic upload (quick one-off)

```python
from google.colab import files
uploaded = files.upload()  # choose movies.csv and ratings.csv
```

```python
import pandas as pd
movies = pd.read_csv("movies.csv")
ratings = pd.read_csv("ratings.csv")
```

### Method 4: Download directly from GitHub (no manual upload)

Replace the URLs with your raw file links.

```python
!wget -O movies.csv  https://raw.githubusercontent.com/<user>/<repo>/main/movies.csv
!wget -O ratings.csv https://raw.githubusercontent.com/<user>/<repo>/main/ratings.csv

import pandas as pd
movies = pd.read_csv("movies.csv")
ratings = pd.read_csv("ratings.csv")
```

---

## 4) Running the notebook

1. (Optional) **Set runtime:** `Runtime → Change runtime type` → pick GPU if you need it.
2. Run cells in order (**Shift+Enter**).
3. If the notebook installs packages, let the cell finish, then continue.

---

## 5) Common issues & tips

* **FileNotFoundError:** Check the path (`/content/...` vs. `/content/drive/...`).
* **Session reset / files gone:** Upload again or use **Drive mount**.
* **Large CSVs:** Use Drive mount; uploads can time out in the browser.
* **Package versions:** You can pin versions, e.g., `!pip install pandas==2.2.2`.

---

## 6) Quick Start (copy/paste)

```python
# 1) Upload CSVs (Method 1)
# Use the folder icon (left), then Upload both files.

# 2) Import & load
import pandas as pd
movies = pd.read_csv("/content/movies.csv")
ratings = pd.read_csv("/content/ratings.csv")

# 3) Peek
movies.head(), ratings.head()
```

Happy learning!
