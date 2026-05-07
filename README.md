# MapReduce Assignment

MapReduce implementation of 5 data analysis tasks using Python and MRJob on Google Colab, built as part of the **Distributed & Web-based Systems** course at **German International University (GIU)**, Spring 2026.

## Tasks

### T1 — Inverted Index
Given multiple text documents, build an inverted index listing the document names in which each word appears.
- **Output format:** `(word, [doc1, doc2, ...])`
- **Colab:** [Open Notebook](https://colab.research.google.com/drive/1d8ZC0SJ0nK9GXe8K9651R-EJA2KL_jls?usp=sharing)

### T2 — Maximum Temperature
Given yearly temperature readings, find the maximum temperature recorded for each year.
- **Output format:** `(year, max_temperature)`
- **Colab:** [Open Notebook](https://colab.research.google.com/drive/1zEjsSSp8TSTbMYVrY3LL4EfRVmCe9jzf?usp=sharing)

### T3 — Movie Ratings Average
Given movie ratings data, calculate the average rating for each movie.
- **Output format:** `(movie_id, average_rating)`
- **Colab:** [Open Notebook](https://colab.research.google.com/drive/1EEl05Vaxnr_IhbiQBuHM4aSsRIjjDl_E?usp=sharing)

### T4 — Product Sales Total
Given product sales records, find the total sales amount for each product.
- **Output format:** `(product_id, total_sales)`
- **Colab:** [Open Notebook](https://colab.research.google.com/drive/1Ph5GFam8BshDX2_JLnDsqZLXGTgmvS_L?usp=sharing)

### T5 — Most Frequent Word *(Bonus)*
Given a text document, compute the frequency of each word and identify the most frequent one.
- **Intermediate output:** `(word, frequency)` for all words
- **Final output:** `(most_frequent_word, frequency)`
- **Colab:** [Open Notebook](https://colab.research.google.com/drive/190CKzJsFZXhc78KKruMYjv9xcQahFfb8?usp=sharing)

## Repository Structure

```
MapReduce-Assignment/
├── T1_Inverted_Index/
│   ├── screenshots/
│   └── InvertedIndex_OUTPUT.txt
├── T2_Maximum_Temperature/
│   ├── screenshots/
│   └── Task2_OUTPUT.txt
├── T3_Movie_Ratings/
│   ├── screenshots/
│   └── T3_OUTPUT.txt
├── T4_Product_Sales/
│   ├── screenshots/
│   └── ProductSales_OUTPUT.txt
└── T5_Most_Frequent_Word/
    ├── screenshots/
    ├── Task5_INTERMEDIATE.txt
    └── Task5_OUTPUT.txt
```

## Technologies

- Python (MRJob)
- Google Colab
- MapReduce paradigm

## Team

| Name | Student ID | Lab |
|------|-----------|-----|
| Ahmed Saadallah | 16008325 | Lab 15 |
| Ahmed Dakroury | 16004521 | Lab 15 |
| Hazem Ahmed | 16005924 | Lab 15 |
| Youssef Ahmed | 16009528 | Lab 15 |

**Course:** Distributed & Web-based Systems — GIU, Spring 2026
