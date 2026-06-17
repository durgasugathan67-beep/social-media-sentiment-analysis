# Instagram Sentiment Analysis using Playwright + Hugging Face

## Project Overview
This project extracts Instagram comments from a brand page and performs sentiment analysis on the collected comments.

The application:
- Opens Instagram using Playwright
- Navigates through posts
- Extracts comments from the first posts
- Uses Hugging Face Transformers for sentiment analysis
- Displays positive and negative sentiment results
- Generates a sentiment summary

---

## Technologies Used

- Python
- Playwright
- Hugging Face Transformers
- VS Code

---

## Project Structure

```plaintext
backend/
│
├── instagram_sentiment.py
├── instagram_test.py
├── scraper.py
│
README.md
```

---

## Installation

Clone repository:

```bash
git clone <your-repository-url>
```

Move into project:

```bash
cd senti-brand
```

Create virtual environment:

```bash
python -m venv .venv
```

Activate environment:

Windows:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install playwright transformers torch
```

Install browser:

```bash
playwright install
```

---

## Run Project

Run:

```bash
python backend/instagram_sentiment.py
```

---

## Features

✔ Instagram comment extraction  
✔ Sentiment classification  
✔ Positive/Negative summary  
✔ Automated browser interaction  

---

## Sample Output

```plaintext
Posts Found: 5

Opening Post 1
Collected: 19 comments

SENTIMENT RESULTS

POSITIVE | 0.99 | Love this collection
NEGATIVE | 0.95 | Delivery was bad

SUMMARY

Positive: 42
Negative: 15
```

---

## Future Improvements

- Store results in CSV
- Dashboard visualization
- Analyze more social platforms
- Real-time monitoring

---

