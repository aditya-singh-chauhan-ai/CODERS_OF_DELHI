# 🤝 Social Network Recommendation System using Python

<div align="center">

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![JSON](https://img.shields.io/badge/JSON-Data%20Handling-lightgrey?style=for-the-badge&logo=json)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter)
![Algorithms](https://img.shields.io/badge/Algorithms-Recommendation%20System-green?style=for-the-badge)

### 📊 "People You May Know" & "Pages You Might Like" — built from scratch in Python

</div>

---

# 📑 Table of Contents

- 📌 Project Overview
- 📂 Project Files
- 🛠 Technologies Used
- 📈 What Each Notebook Does
- 🧠 How the Recommendation Logic Works
- 🚀 Getting Started
- 📊 Sample Output
- 🎯 Future Improvements
- 👨‍💻 Author

---

# 📌 Project Overview

This project implements a mini **social network recommendation engine** using pure Python and JSON — no external ML libraries. It mimics two classic features seen on platforms like Facebook and LinkedIn:

- 👥 **People You May Know** — suggests new friends based on mutual connections
- 📄 **Pages You Might Like** — suggests pages based on pages liked by similar users

The project is broken down into four notebooks that walk through loading raw data, exploring it, cleaning it, and finally building the two recommendation algorithms.

---

# 📂 Project Files

```
📦 Social-Network-Recommendation-System
│
├── 📓 _01_introduction.ipynb            # Load & explore the raw JSON dataset
├── 📓 _02_data_cleaning.ipynb           # Clean and preprocess the dataset
├── 📓 _03_people_you_may_know.ipynb     # Friend recommendation algorithm
├── 📓 _04_Pages_you_might_like.ipynb    # Page recommendation algorithm
├── 📄 datas.json                        # Sample dataset (introduction)
├── 📄 data2.json                        # Raw dataset (for cleaning)
├── 📄 cleaned_data2.json                # Output of the cleaning step
├── 📄 massive.json                      # Larger dataset used for recommendations
└── 📄 README.md                         # Project documentation
```

---

# 🛠 Technologies Used

| Technology | Purpose |
|------------|----------|
| 🐍 Python | Core Programming Language |
| 🧾 JSON | Data Storage & Interchange Format |
| 📦 `json` module | Reading and writing data files |
| 🧩 Sets & Dictionaries | Efficient mutual-friend / shared-page computation |
| 📓 Jupyter Notebook | Development Environment |

---

# 📈 What Each Notebook Does

### 1️⃣ `_01_introduction.ipynb`
✔ Loads the raw JSON dataset (`datas.json`)

✔ Explores the structure of `users` and `pages`

✔ Displays each user's friends and liked pages in a readable format

### 2️⃣ `_02_data_cleaning.ipynb`
✔ Removes users with missing/empty names

✔ Removes duplicate friend entries for each user

✔ Removes inactive users (no friends and no liked pages)

✔ Removes duplicate pages

✔ Saves the cleaned dataset to `cleaned_data2.json`

### 3️⃣ `_03_people_you_may_know.ipynb`
✔ Builds a friend-suggestion engine based on **mutual friends**

✔ Counts how many mutual friends the target user shares with each candidate

✔ Ranks and returns suggestions sorted by mutual friend count (descending)

### 4️⃣ `_04_Pages_you_might_like.ipynb`
✔ Builds a page-suggestion engine based on **shared liked pages**

✔ Finds users with overlapping interests (liked pages in common)

✔ Weighs unliked pages by how many shared pages exist with each similar user

✔ Ranks and returns page suggestions sorted by score (descending)

---

# 🧠 How the Recommendation Logic Works

**People You May Know:**
1. Get the direct friends of the target user
2. For each direct friend, look at *their* friends (friends-of-friends)
3. Exclude the user themself and existing direct friends
4. Count how often each candidate appears — more mutual friends = higher rank

**Pages You Might Like:**
1. Get the pages liked by the target user
2. Compare with other users to find shared liked pages
3. For every page those similar users liked (that the target hasn't), add a score weighted by the number of shared pages
4. Sort pages by total score — higher overlap with similar users = higher rank

---

# 🚀 Getting Started

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/aditya-singh-chauhan-ai/CODERS_OF_DELHI
```

---

## 2️⃣ Requirements

No external libraries are required — only Python's built-in `json` module.

```bash
pip install notebook
```

---

## 3️⃣ Run the Notebooks

```bash
jupyter notebook
```

Run in this order for the full pipeline:

```
_01_introduction.ipynb
_02_data_cleaning.ipynb
_03_people_you_may_know.ipynb
_04_Pages_you_might_like.ipynb
```

> **Note:** Make sure the required JSON files (`datas.json`, `data2.json`, `massive.json`) are in the same directory as the notebooks before running them.

---

# 📊 Sample Output

**People You May Know** (for `user_id = 2`):
```
[4, 8, 10, 11, 12, 9, 13]
```

**Pages You Might Like** (for `user_id = 3`):
```
[102, 107, 108]
```

**Data Cleaning:**
```
Data has been cleaned
```

---

# 🎯 Future Improvements

- 📊 Add similarity scoring (Jaccard Index / Cosine Similarity)
- 🌐 Turn this into a Flask/Streamlit web app
- 🗄️ Move from JSON to a proper database (SQLite/MongoDB)
- 📈 Visualize the social graph with NetworkX
- 🤖 Extend with ML-based collaborative filtering
- ✅ Add unit tests for the recommendation functions

---

# 👨‍💻 Author

**ADITYA SINGH CHAUHAN**

Computer Science Engineering Student

Python | Data Structures & Algorithms | AI

---

# ⭐ If you like this project

Give it a ⭐ on GitHub!

---

## 📬 Connect

Feel free to fork this project, improve it, and share your ideas!

Happy Coding! 🚀
