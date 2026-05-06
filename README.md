\# 🧠 NLP Preprocessing Pipeline for Cyberbullying Detection



\## 📌 Project Overview



This project presents a \*\*robust and production-inspired NLP preprocessing pipeline\*\* designed to prepare textual data for cyberbullying detection models.



The goal is to transform raw, noisy, and heterogeneous text data into a \*\*clean, consistent, and high-quality dataset\*\* suitable for training modern NLP models such as Transformers (e.g., BERT, RoBERTa).



\---



\## 🎯 Project Objective



The objective is to:

\- Preprocess textual data for a classification task

\- Fine-tune a pre-trained Transformer model (e.g., BERT, RoBERTa)

\- Evaluate model performance using standard NLP metrics



The selected task is \*\*Cyberbullying Detection\*\*.



\---



\## ⚙️ Project Pipeline



1\. Dataset selection and merging  

2\. Language detection and filtering  

3\. Text preprocessing and cleaning  

4\. Noise and outlier removal  

5\. Dataset preparation (train/test split)  

6\. Transformer model fine-tuning  

7\. Model evaluation (Accuracy, F1-score, Precision, Recall)



\---



\## 📂 Datasets



The project combines two complementary datasets:



\* \*\*Dataset A — Cyberbullying Comments\*\*



&#x20; \* Manually labeled (binary classification)

&#x20; \* Labels: `0 = Not Bullying`, `1 = Cyberbullying`



\* \*\*Dataset B — Cyberbullying Tweets\*\*



&#x20; \* Fine-grained categories (e.g., insult, threat, etc.)

&#x20; \* Converted into binary labels:



&#x20;   \* `not\_cyberbullying → 0`

&#x20;   \* all other categories → `1`



After merging, the dataset contains:



\* Multiple text sources (comments + tweets)

\* Real-world noise and inconsistencies

\* Diverse writing styles (formal, slang, abusive language)



\---



\## ⚙️ Preprocessing Pipeline



The pipeline is designed to \*\*progressively clean and refine the dataset\*\* while preserving meaningful linguistic signals.



\### 1️⃣ Dataset Merging



\* Unified schema: `text`, `label`, `source`

\* Removed missing values



\---



\### 2️⃣ 🌍 Language Detection



\* Dual approach:



&#x20; \* Primary: `langdetect`

&#x20; \* Fallback: `langid`

\* Strategy:



&#x20; \* Keep \*\*English texts\*\*

&#x20; \* Keep \*\*unknown texts\*\* (avoid losing valuable noisy samples)

&#x20; \* Remove other languages



📊 Includes visualization of language distribution.



\---



\### 3️⃣ 🧹 Transformer-Friendly Text Cleaning



A \*\*soft cleaning strategy\*\* designed for Transformer models:



\* Remove:



&#x20; \* URLs

&#x20; \* Emails

&#x20; \* HTML tags/entities

\* Normalize:



&#x20; \* Mentions → `@user`

&#x20; \* Repeated characters (`soooo → soo`)

&#x20; \* Repeated punctuation (`!!! → !!`)

\* Preserve:



&#x20; \* Case structure (important for models)

&#x20; \* Informal language (slang, insults)



\---



\### 4️⃣ 🧽 Data Quality Refinement



\#### ✔️ Short Text Removal



\* Remove texts ≤ 10 characters after cleaning



\#### ✔️ Duplicate Removal



\* Normalize text and remove exact duplicates



\#### ✔️ Conflict Resolution



\* Remove samples with identical text but conflicting labels



\---



\### 5️⃣ 🚫 Noise / Outlier Detection (Key Contribution)



A hybrid rule-based system to remove \*\*nonsensical or corrupted text\*\*:



\#### 🔍 Techniques Used:



\* \*\*Dictionary-based filtering\*\*



&#x20; \* Measures ratio of valid words

\* \*\*Character noise detection\*\*



&#x20; \* Detects excessive symbols/digits

\* \*\*Repetition detection\*\*



&#x20; \* Identifies patterns like `aaaaaa`, `!!!!!!`



\#### 🧠 Decision Logic:



A sample is removed if:



\* Low valid word ratio \*\*AND\*\*

\* High character noise

&#x20; \*\*OR\*\*

\* Excessive repetition



\#### 🎯 Goal:



Remove:



\* Keyboard smashing (`asdjkl123!!!`)

\* Random symbol sequences



While keeping:



\* Slang (`bro this is lit`)

\* Noisy but meaningful insults (`heloo u idiottt`)



\---



\## 📊 Final Output



The result is a:



\* Cleaned

\* Deduplicated

\* Language-filtered

\* Noise-reduced dataset



👉 Ready for:



\* Feature extraction

\* Model training (ML / Deep Learning / Transformers)



\---



\## 🧠 Key Design Principles



\* ⚖️ \*\*Balance between cleaning and information preservation\*\*

\* 🧩 \*\*Modular pipeline (each step independent and testable)\*\*

\* 🛡️ \*\*Robustness to real-world noisy data\*\*

\* 🚀 \*\*Compatibility with modern NLP models\*\*



\---



\## 🛠️ Technologies Used



\* Python

\* pandas

\* numpy

\* matplotlib / seaborn

\* nltk (dictionary filtering)

\* langdetect + langid (language detection)

\* regex (text normalization)



\---



\## ⚠️ Dataset Access



Due to size and licensing constraints, datasets are not included in this repository.



👉 You can download them from Kaggle:



\- CyberBullying Comments Dataset: https://www.kaggle.com/datasets/soorajtomar/cyberbullying-tweets



\- Cyberbullying Tweets Dataset: https://www.kaggle.com/datasets/andrewmvd/cyberbullying-classification



After downloading:

1\. Place the files in a local folder

2\. Update the file paths in the notebook accordingly---



\## 🚀 Future Work



\* Train Transformer models (BERT, RoBERTa)

\* Hyperparameter tuning

\* Model evaluation (F1-score, confusion matrix)

\* Deploy as an API or moderation tool



\---



\## 👥 Authors



\- BENDAHMANE RAOUANE

&#x20; - Data Preprocessing \& Pipeline Design  

&#x20; - GitHub: https://github.com/rawawan



\- Teammate 1 LYCIA BOUMAZA  

&#x20; - Data Collection \& Cleaning  



\- Teammate 2 LYSA BOUARIOUA

&#x20; - Analysis \& Visualization  



\---



\## 🚀 Future Work / Extensions



\- Compare multiple transformer models (BERT, RoBERTa, DistilBERT)

\- Hyperparameter tuning

\- Multi-language classification



\---



\## ⭐ Final Note



This project demonstrates how \*\*careful preprocessing is critical\*\* in NLP tasks.

A well-designed pipeline can significantly improve model performance by ensuring that \*\*only meaningful and high-quality data is used for training\*\*.



