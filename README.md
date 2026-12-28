# Hebrew Text Search and Classification

How well can a computer search and sort Hebrew news articles, and does it help to break the words down first?

This project compares three ways of turning text into numbers (**TF-IDF**, **Doc2Vec** and **BERT**) on about 20,000 Hebrew news articles.

## Key Findings

- **TF-IDF won all nine comparisons.** With a small neural network it reached 73% to 88% accuracy, ahead of Doc2Vec (63% to 72%) and BERT (50% to 59%).
- **Breaking words down made little difference.** With TF-IDF, whole words, split words and roots scored within about 4 points of each other.
- **Clustering without labels did not work.** K-means stayed between 50% and 56%, close to a coin flip.

The BERT model used here (`bert-base-nli-mean-tokens`) was trained on English, which probably explains its weak results. A Hebrew model would be a fairer test.

## The Data

There are 19,962 articles in three groups. The groups follow the order of the article IDs and do not overlap.

| Group | Articles |
| --- | ---: |
| A | 6,203 |
| B | 7,720 |
| C | 6,039 |

Every article comes in three forms:

| Form | What it means | Folder |
| --- | --- | --- |
| Whole words | The original words, with punctuation separated | `docs/Clean_Punctuation` |
| Split words | Prefixes and suffixes separated, such as "שבמצח" => "שב מצח" | `docs/prefSufWord` |
| Roots | Words reduced to their roots | `docs/rootWord` |

## How It Works

1. **Clean:** remove digits, punctuation and Hebrew stop words. Stop words are removed for TF-IDF only.
2. **Convert to vectors:** use TF-IDF (written from scratch, with document length normalization), Doc2Vec (Gensim) or BERT (Sentence Transformers).
3. **Search:** rank the articles by cosine similarity to a query, using TF-IDF and Doc2Vec.
4. **Tell the groups apart:** take two groups at a time and try to separate them with k-means and with a small neural network (Keras), trained on 80% of the articles and tested on the other 20%.

## Results

### Telling the groups apart

Neural network accuracy on the test articles. The best score in each row is in bold.

| Groups | Text form | TF-IDF | Doc2Vec | BERT |
| --- | --- | ---: | ---: | ---: |
| A vs. B | Whole words | **82.9%** | 62.9% | 59.0% |
| A vs. B | Split words | **81.7%** | 64.0% | 56.8% |
| A vs. B | Roots | **81.5%** | 63.4% | 56.1% |
| A vs. C | Whole words | **88.2%** | 71.5% | 57.7% |
| A vs. C | Split words | **86.9%** | 70.4% | 57.9% |
| A vs. C | Roots | **87.6%** | 70.7% | 50.0% |
| C vs. B | Whole words | **75.8%** | 64.5% | 55.7% |
| C vs. B | Split words | **73.3%** | 62.7% | 54.8% |
| C vs. B | Roots | **77.3%** | 64.2% | 55.2% |

Always guessing the larger group would score 51% to 56%.

The full scores, including F1, precision, recall and k-means, are in [`plots/results.txt`](plots/results.txt).

### Search example

The query was `חמאס מלחמה עזה טיל טילים פלסטינים` (Hamas, war, Gaza, missile, missiles, Palestinians). Click a file name to read the article.

<details>
<summary><b>Top 10 results with TF-IDF</b></summary>

|Whole words| Similarity |Split words| Similarity |Roots| Similarity |
| ------------- | ------------- | ------------- | ------------- |------------- | ------------- |
| [2544137.txt](docs/Clean_Punctuation/2544137.txt)|0.633 | [2763273prefsuf.txt](docs/Clean_Punctuation/2763273.txt)|0.237 |[2516532root.txt](docs/Clean_Punctuation/2516532.txt)|0.258 |
| [1763006.txt](docs/Clean_Punctuation/1763006.txt)|0.603 | [3224668prefsuf.txt](docs/Clean_Punctuation/3224668.txt)|0.236 |[1763006root.txt](docs/Clean_Punctuation/1763006.txt)|0.255 |
| [3200525.txt](docs/Clean_Punctuation/3200525.txt)|0.593 | [1682206prefsuf.txt](docs/Clean_Punctuation/1682206.txt)|0.232 |[2763273root.txt](docs/Clean_Punctuation/2763273.txt)|0.248 |
| [3224668.txt](docs/Clean_Punctuation/3224668.txt)|0.553 | [1716814prefsuf.txt](docs/Clean_Punctuation/1716814.txt)|0.215 |[2764728root.txt](docs/Clean_Punctuation/2764728.txt)|0.244 |
| [2763273.txt](docs/Clean_Punctuation/2763273.txt)|0.549 | [3200181prefsuf.txt](docs/Clean_Punctuation/3200181.txt)|0.214 |[3224668root.txt](docs/Clean_Punctuation/3224668.txt)|0.240 |
| [3227173.txt](docs/Clean_Punctuation/3227173.txt)|0.530 | [3227173prefsuf.txt](docs/Clean_Punctuation/3227173.txt)|0.214 |[2589060root.txt](docs/Clean_Punctuation/2589060.txt)|0.237 |
| [2767441.txt](docs/Clean_Punctuation/2767441.txt)|0.524 | [2762821prefsuf.txt](docs/Clean_Punctuation/2762821.txt)|0.209 |[3044679root.txt](docs/Clean_Punctuation/3044679.txt)|0.236 |
| [1863195.txt](docs/Clean_Punctuation/1863195.txt)|0.508 | [2544137prefsuf.txt](docs/Clean_Punctuation/2544137.txt)|0.209 |[3234654root.txt](docs/Clean_Punctuation/3234654.txt)|0.235 |
| [3234654.txt](docs/Clean_Punctuation/3234654.txt)|0.500 | [2546411prefsuf.txt](docs/Clean_Punctuation/2546411.txt)|0.207 |[3200181root.txt](docs/Clean_Punctuation/3200181.txt)|0.231 |
| [2767820.txt](docs/Clean_Punctuation/2767820.txt)|0.499 | [1716669prefsuf.txt](docs/Clean_Punctuation/1716669.txt)|0.207 |[1716814root.txt](docs/Clean_Punctuation/1716814.txt)|0.228 |

</details>

<details>
<summary><b>Top 10 results with Doc2Vec</b></summary>

|Whole words| Similarity |Split words| Similarity |Roots| Similarity |
| ------------- | ------------- | ------------- | ------------- |------------- | ------------- |
| [2815711.txt](docs/Clean_Punctuation/2815711.txt)|0.838 | [3215204prefsuf.txt](docs/Clean_Punctuation/3215204.txt)|0.845 | [2654951root.txt](docs/Clean_Punctuation/2654951.txt)|0.843 |
| [3184780.txt](docs/Clean_Punctuation/3184780.txt)|0.826 | [1811559prefsuf.txt](docs/Clean_Punctuation/1811559.txt)|0.821 | [3204941root.txt](docs/Clean_Punctuation/3204941.txt)|0.841 |
| [1608580.txt](docs/Clean_Punctuation/1608580.txt)|0.818 | [1811562prefsuf.txt](docs/Clean_Punctuation/1811562.txt)|0.807 | [1811562root.txt](docs/Clean_Punctuation/1811562.txt)|0.815 |
| [1743096.txt](docs/Clean_Punctuation/1743096.txt)|0.811 | [3225440prefsuf.txt](docs/Clean_Punctuation/3225440.txt)|0.796 | [1853284root.txt](docs/Clean_Punctuation/1853284.txt)|0.808 |
| [3244484.txt](docs/Clean_Punctuation/3244484.txt)|0.808 | [3218931prefsuf.txt](docs/Clean_Punctuation/3218931.txt)|0.795 | [2649467root.txt](docs/Clean_Punctuation/2649467.txt)|0.807 |
| [3206106.txt](docs/Clean_Punctuation/3206106.txt)|0.804 | [2759660prefsuf.txt](docs/Clean_Punctuation/2759660.txt)|0.794 | [3164207root.txt](docs/Clean_Punctuation/3164207.txt)|0.795 |
| [3173668.txt](docs/Clean_Punctuation/3173668.txt)|0.802 | [2771551prefsuf.txt](docs/Clean_Punctuation/2771551.txt)|0.793 | [3125850root.txt](docs/Clean_Punctuation/3125850.txt)|0.794 |
| [3026879.txt](docs/Clean_Punctuation/3026879.txt)|0.795 |  [3215394prefsuf.txt](docs/Clean_Punctuation/3215394.txt)|0.793 | [3173668root.txt](docs/Clean_Punctuation/3173668.txt)|0.786 |
| [3036123.txt](docs/Clean_Punctuation/3036123.txt)|0.793 | [2931445prefsuf.txt](docs/Clean_Punctuation/2931445.txt)|0.790 | [1811559root.txt](docs/Clean_Punctuation/1811559.txt)|0.781 |
| [2683497.txt](docs/Clean_Punctuation/2683497.txt)|0.787 | [1544126prefsuf.txt](docs/Clean_Punctuation/1544126.txt)|0.787 | [3209043root.txt](docs/Clean_Punctuation/3209043.txt)|0.776 |

</details>

### All plots

Each plot shows the k-means clusters next to the real groups.

<details>
<summary><b>Groups A vs. B</b></summary>

#### Whole words, TF-IDF

![TF-IDF plot, whole words, groups A, B](plots/A,%20B%20Clean_Punctuation%20TF-IDF.png)

![TF-IDF scores, whole words, groups A, B](plots/A,%20B%20Clean_Punctuation%20TF-IDF_table.jpeg)

#### Whole words, Doc2Vec

![Doc2Vec plot, whole words, groups A, B](plots/A,%20B%20Clean_Punctuation%20doc2vec.png)

![Doc2Vec scores, whole words, groups A, B](plots/A,%20B%20Clean_Punctuation%20doc2vec_table.jpeg)

#### Whole words, BERT

![BERT plot, whole words, groups A, B](plots/A,%20B%20Clean_Punctuation%20BERT.png)

![BERT scores, whole words, groups A, B](plots/A,%20B%20Clean_Punctuation%20BERT_table.jpeg)

#### Split words, TF-IDF

![TF-IDF plot, split words, groups A, B](plots/A,%20B%20prefSufWord%20TF-IDF.png)

![TF-IDF scores, split words, groups A, B](plots/A,%20B%20prefSufWord%20TF-IDF_table.jpeg)

#### Split words, Doc2Vec

![Doc2Vec plot, split words, groups A, B](plots/A,%20B%20prefSufWord%20doc2vec.png)

![Doc2Vec scores, split words, groups A, B](plots/A,%20B%20prefSufWord%20doc2vec_table.jpeg)

#### Split words, BERT

![BERT plot, split words, groups A, B](plots/A,%20B%20prefSufWord%20BERT.png)

![BERT scores, split words, groups A, B](plots/A,%20B%20prefSufWord%20BERT_table.jpeg)

#### Roots, TF-IDF

![TF-IDF plot, roots, groups A, B](plots/A,%20B%20rootWord%20TF-IDF.png)

![TF-IDF scores, roots, groups A, B](plots/A,%20B%20rootWord%20TF-IDF_table.jpeg)

#### Roots, Doc2Vec

![Doc2Vec plot, roots, groups A, B](plots/A,%20B%20rootWord%20doc2vec.png)

![Doc2Vec scores, roots, groups A, B](plots/A,%20B%20rootWord%20doc2vec_table.jpeg)

#### Roots, BERT

![BERT plot, roots, groups A, B](plots/A,%20B%20rootWord%20BERT.png)

![BERT scores, roots, groups A, B](plots/A,%20B%20rootWord%20BERT_table.jpeg)

</details>

<details>
<summary><b>Groups A vs. C</b></summary>

#### Whole words, TF-IDF

![TF-IDF plot, whole words, groups A, C](plots/A,%20C%20Clean_Punctuation%20TF-IDF.png)

![TF-IDF scores, whole words, groups A, C](plots/A,%20C%20Clean_Punctuation%20TF-IDF_table.jpeg)

#### Whole words, Doc2Vec

![Doc2Vec plot, whole words, groups A, C](plots/A,%20C%20Clean_Punctuation%20doc2vec.png)

![Doc2Vec scores, whole words, groups A, C](plots/A,%20C%20Clean_Punctuation%20doc2vec_table.jpeg)

#### Whole words, BERT

![BERT plot, whole words, groups A, C](plots/A,%20C%20Clean_Punctuation%20BERT.png)

![BERT scores, whole words, groups A, C](plots/A,%20C%20Clean_Punctuation%20BERT_table.jpeg)

#### Split words, TF-IDF

![TF-IDF plot, split words, groups A, C](plots/A,%20C%20prefSufWord%20TF-IDF.png)

![TF-IDF scores, split words, groups A, C](plots/A,%20C%20prefSufWord%20TF-IDF_table.jpeg)

#### Split words, Doc2Vec

![Doc2Vec plot, split words, groups A, C](plots/A,%20C%20prefSufWord%20doc2vec.png)

![Doc2Vec scores, split words, groups A, C](plots/A,%20C%20prefSufWord%20doc2vec_table.jpeg)

#### Split words, BERT

![BERT plot, split words, groups A, C](plots/A,%20C%20prefSufWord%20BERT.png)

![BERT scores, split words, groups A, C](plots/A,%20C%20prefSufWord%20BERT_table.jpeg)

#### Roots, TF-IDF

![TF-IDF plot, roots, groups A, C](plots/A,%20C%20rootWord%20TF-IDF.png)

![TF-IDF scores, roots, groups A, C](plots/A,%20C%20rootWord%20TF-IDF_table.jpeg)

#### Roots, Doc2Vec

![Doc2Vec plot, roots, groups A, C](plots/A,%20C%20rootWord%20doc2vec.png)

![Doc2Vec scores, roots, groups A, C](plots/A,%20C%20rootWord%20doc2vec_table.jpeg)

#### Roots, BERT

![BERT plot, roots, groups A, C](plots/A,%20C%20rootWord%20BERT.png)

![BERT scores, roots, groups A, C](plots/A,%20C%20rootWord%20BERT_table.jpeg)

</details>

<details>
<summary><b>Groups C vs. B</b></summary>

#### Whole words, TF-IDF

![TF-IDF plot, whole words, groups C, B](plots/C,%20B%20Clean_Punctuation%20TF-IDF.png)

![TF-IDF scores, whole words, groups C, B](plots/C,%20B%20Clean_Punctuation%20TF-IDF_table.jpeg)

#### Whole words, Doc2Vec

![Doc2Vec plot, whole words, groups C, B](plots/C,%20B%20Clean_Punctuation%20doc2vec.png)

![Doc2Vec scores, whole words, groups C, B](plots/C,%20B%20Clean_Punctuation%20doc2vec_table.jpeg)

#### Whole words, BERT

![BERT plot, whole words, groups C, B](plots/C,%20B%20Clean_Punctuation%20BERT.png)

![BERT scores, whole words, groups C, B](plots/C,%20B%20Clean_Punctuation%20BERT_table.jpeg)

#### Split words, TF-IDF

![TF-IDF plot, split words, groups C, B](plots/C,%20B%20prefSufWord%20TF-IDF.png)

![TF-IDF scores, split words, groups C, B](plots/C,%20B%20prefSufWord%20TF-IDF_table.jpeg)

#### Split words, Doc2Vec

![Doc2Vec plot, split words, groups C, B](plots/C,%20B%20prefSufWord%20doc2vec.png)

![Doc2Vec scores, split words, groups C, B](plots/C,%20B%20prefSufWord%20doc2vec_table.jpeg)

#### Split words, BERT

![BERT plot, split words, groups C, B](plots/C,%20B%20prefSufWord%20BERT.png)

![BERT scores, split words, groups C, B](plots/C,%20B%20prefSufWord%20BERT_table.jpeg)

#### Roots, TF-IDF

![TF-IDF plot, roots, groups C, B](plots/C,%20B%20rootWord%20TF-IDF.png)

![TF-IDF scores, roots, groups C, B](plots/C,%20B%20rootWord%20TF-IDF_table.jpeg)

#### Roots, Doc2Vec

![Doc2Vec plot, roots, groups C, B](plots/C,%20B%20rootWord%20doc2vec.png)

![Doc2Vec scores, roots, groups C, B](plots/C,%20B%20rootWord%20doc2vec_table.jpeg)

#### Roots, BERT

![BERT plot, roots, groups C, B](plots/C,%20B%20rootWord%20BERT.png)

![BERT scores, roots, groups C, B](plots/C,%20B%20rootWord%20BERT_table.jpeg)

</details>

## Getting Started

The code uses Windows-style file paths, so it runs on Windows as is.

```bash
git clone https://github.com/Y-B-Class-Projects/NLP_HEBREW_TF_IDF.git
cd NLP_HEBREW_TF_IDF
pip install numpy pandas scipy scikit-learn matplotlib seaborn tqdm nltk gensim sentence-transformers keras tensorflow dataframe-image
python main.py
```

By default, `main.py` runs the group comparison. To run the search example, call `EX_3_2_code()` in `main()`.

The project was written in early 2022, so newer library versions may need small changes.

## Project Structure

| File | Purpose |
| --- | --- |
| `main.py` | Runs the experiments |
| `tfidf.py` | TF-IDF, written from scratch |
| `doc2vec.py` | Doc2Vec vectors and search |
| `BERT.py` | BERT vectors |
| `utils.py` | Reading files, k-means, the neural network and plots |
| `data.csv` | The group of each article |

## Authors

Baruch Baksht and Israel Rolnik, as part of an Information Retrieval course at the Jerusalem College of Technology.
