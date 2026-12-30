# Hi, I'm Osama Butt 👋

**Data Science · Machine Learning · Deep Learning · NLP · Big Data · Time Series · Recommender Systems**

I build end-to-end ML and data analysis projects in **Python** and **R**, from text processing pipelines and statistical modeling to neural networks, transformers, and distributed data workflows. Currently completing a Master's thesis in collaboration with **Snower Oy** on radar-based road surface classification.

---

## 🛠 Technical Skills

**Languages:** Python · R · SQL · LaTeX · Bash

**Data & ML:** pandas · numpy · scipy · scikit-learn · scikit-surprise · XGBoost · PyTorch · TensorFlow/Keras · Keras Tuner · Hugging Face Transformers · Hugging Face Optimum · PySpark (MLlib) · NetworkX · python-louvain · TimesFM · Data Analysis · AI–ML–LLM · A/B Testing

**Visualisation:** matplotlib · seaborn · Power BI · Tableau · Advanced MS Excel

**Time Series & Stats (R):** TSA · forecast · urca · tseries · lmtest · stats

**Cloud & DevOps:** AWS · Azure · Huawei Cloud · OpenStack · Terraform · Ansible · Docker · Docker Compose · Portainer · Nginx · Kubernetes · kubectl · Helm · Rancher · NFS · MySQL/MariaDB · WordPress · PHP · Linux (Ubuntu)

**Tools:** Git · VS Code · PyCharm · Jupyter · Google Colab · Kaggle · Overleaf · Selenium · OpenAI · Claude · DeepSeek · Copilot · Google Gemini

---

## 🚀 Featured Projects

### Radar-Based Road Surface Classification (Master's Thesis × Snower Oy)
- **[road-surface-classification-radar](https://github.com/obutt123/road-surface-classification-radar)** — Classifies road surface condition (dry, wet, snow, ice, black ice) from single-channel 60 GHz pulsed coherent radar signals. Five models (SVM, Random Forest, XGBoost, 1D CNN, CNN-LSTM), 33 engineered features per radar envelope, grouped (sensor + day) CV, and trust-filtered network-wide pseudo-labeling to handle cross-sensor generalization with only one labeled sensor. Includes a custom reliability diagnostic for silent model collapse and an independent held-out evaluation.

### Recommender Systems
- **[group-recommender-systems](https://github.com/obutt123/group-recommender-systems)** — Full group recommendation pipeline: user-based CF, Enhanced SDAA sequential aggregation, SLiM-MAD diversification, fair counterfactual explanations.

### Deep Learning (PyTorch)
- **[mlp-gradient-and-autograd-implementation](https://github.com/obutt123/mlp-gradient-and-autograd-implementation)** — Manual gradient derivation + NumPy MLP + PyTorch regression.
- **[cnn-image-denoising-unet](https://github.com/obutt123/cnn-image-denoising-unet)** — U-Net CNN for image denoising on STL10.
- **[esc50-sound-classification-cnn](https://github.com/obutt123/esc50-sound-classification-cnn)** — 1-D CNN (SoundNet) environmental sound classification with hyperparameter sweeps.
- **[lstm-character-text-generation](https://github.com/obutt123/lstm-character-text-generation)** — Character-level LSTM text generation on *Alice's Adventures in Wonderland*.
- **[transformer-machine-translation](https://github.com/obutt123/transformer-machine-translation)** — Transformer encoder–decoder French → English translation.
- **[gan-mnist-digit-generation](https://github.com/obutt123/gan-mnist-digit-generation)** — GAN for MNIST handwritten digit generation.

### NLP & Text Mining
- **[automated-essay-scoring](https://github.com/obutt123/automated-essay-scoring)** — Comparing classical ML (Random Forest, Ridge), BiLSTM with attention, and DistilBERT for essay scoring. Best: Random Forest with QWK 0.717, MAE 0.434.
- **[gutenberg-text-pipeline](https://github.com/obutt123/gutenberg-text-pipeline)** — Project Gutenberg scraper + tokenizer/lemmatizer + vocabulary statistics.
- **[topic-modeling-20newsgroups](https://github.com/obutt123/topic-modeling-20newsgroups)** — LSA, PLSA (NMF-KL), and LDA topic models on 20 Newsgroups.
- **[hmm-algorithms](https://github.com/obutt123/hmm-algorithms)** — Forward–Backward, Viterbi, and Baum–Welch in NumPy.
- **[hmm-sentence-modeling](https://github.com/obutt123/hmm-sentence-modeling)** — HMM analysis of generated sentences with hmmlearn.
- **[ngram-language-models](https://github.com/obutt123/ngram-language-models)** — N-gram theory, smoothing, generation, capabilities.
- **[paragraph-embedding-doc2vec](https://github.com/obutt123/paragraph-embedding-doc2vec)** — Doc2Vec paragraph embeddings + nearest-neighbor retrieval.
- **[zipf-law-analysis](https://github.com/obutt123/zipf-law-analysis)** — Zipf's law fitting on Gutenberg top-20 with plots.
- **[lexical-dispersion-analysis](https://github.com/obutt123/lexical-dispersion-analysis)** — Lexical dispersion plot on *Pride and Prejudice*.
- **[text-concordance-tool](https://github.com/obutt123/text-concordance-tool)** — Concordance viewer for *Frankenstein*.
- **[collocation-distance-analysis](https://github.com/obutt123/collocation-distance-analysis)** — Collocation distance statistics + significance tests.
- **[vocabulary-pruning](https://github.com/obutt123/vocabulary-pruning)** — Vocabulary pruning utilities.
- **[regex-phrase-extraction](https://github.com/obutt123/regex-phrase-extraction)** — Regex extraction of `"for ... years"` phrases.
- **[document-feature-lexical-density](https://github.com/obutt123/document-feature-lexical-density)** — Lexical density metric.
- **[zipf-law-importance](https://github.com/obutt123/zipf-law-importance)** — Notes on why Zipf's law matters.

### Big Data & Spark
- **[spark-mapreduce-analysis](https://github.com/obutt123/spark-mapreduce-analysis)** — PySpark MapReduce word-frequency analysis + Monte Carlo π.
- **[locality-sensitive-hashing-spark](https://github.com/obutt123/locality-sensitive-hashing-spark)** — MinHash, Jaccard estimation, S-curve, and PySpark shingling.
- **[frequent-itemset-mining](https://github.com/obutt123/frequent-itemset-mining)** — A-Priori + PySpark FP-Growth on MovieLens 1M.
- **[gmm-paragraph-clustering](https://github.com/obutt123/gmm-paragraph-clustering)** — TF-IDF + SVD + Gaussian Mixture Model topic clustering.
- **[tfidf-variant-comparison](https://github.com/obutt123/tfidf-variant-comparison)** — Comparison of three TF-IDF weighting variants.
- **[newsgroups-pca-tsne-visualization](https://github.com/obutt123/newsgroups-pca-tsne-visualization)** — PCA & t-SNE + Word2Vec embeddings on 20 Newsgroups.
- **[bfs-web-crawler](https://github.com/obutt123/bfs-web-crawler)** — Breadth-first web crawler with duplicate prevention.

### Time Series, Statistics & Graphs
- **[time-series-arima-forecasting](https://github.com/obutt123/time-series-arima-forecasting)** — ARIMA order selection, diagnostics, forecasting in R.
- **[hypothesis-testing-and-metrics](https://github.com/obutt123/hypothesis-testing-and-metrics)** — Hypothesis testing + classification metrics.
- **[microarray-multiple-testing-r](https://github.com/obutt123/microarray-multiple-testing-r)** — Bonferroni / Benjamini–Hochberg, two-sample t-tests.
- **[resampling-bootstrap-r](https://github.com/obutt123/resampling-bootstrap-r)** — Bootstrap, unique-sample ratio, standard error in R.
- **[graph-analysis-networkx](https://github.com/obutt123/graph-analysis-networkx)** — PageRank, centrality, communities on Facebook ego network.
- **[em-algorithm-convergence](https://github.com/obutt123/em-algorithm-convergence)** — Proof of EM log-likelihood monotonicity.
- **[multivariate-gaussian-pdf](https://github.com/obutt123/multivariate-gaussian-pdf)** — Multivariate Gaussian PDF from scratch in NumPy.

---

## 📫 Contact

- **GitHub:** [@obutt123](https://github.com/obutt123)