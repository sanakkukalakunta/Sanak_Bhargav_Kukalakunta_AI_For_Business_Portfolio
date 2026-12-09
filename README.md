# Applied AI Solutions for Business and Technology<br>

## Sanak Bhargav Kukalakunta<br>

**Applied AI for Business Learning Portfolio - Hands-On Projects**<br>

---

## TL;DR<br>

Seven projects, five problem types, one habit: **never trust a number until I know how it was produced.**<br>
Here is the whole course in one glance:<br>

```
Predict a price          Module 1   Random Forest, tuned          test RMSE ~ 41.6k
Judge a classifier       Module 2   SGD vs Random Forest on MNIST  RF F1 0.93, AUC 0.998
Classify wines           Module 3   Scaled + tuned RBF SVM         97.8% test accuracy
Grow a forest by hand    Module 4   1,000 weak trees voting        87.3% (single tree 86.0%)
Shrink the data          Module 5   PCA, t-SNE, LLE, MDS, LDA      PCA helped SGD, hurt RF
Teach a network          Module 6   Keras MLP + callbacks          97.6% test accuracy
Catch spam               Module 7   Bag-of-Words + neural net      98.7% accuracy, spam F1 0.95
```

---

## Contents<br>

1. [Projects Completed](#projects-completed)<br>
2. [Project Briefs](#project-briefs)<br>
3. [Skills Matrix](#skills-matrix)<br>
4. [Debugging Log: Things That Went Wrong](#debugging-log-things-that-went-wrong)<br>
5. [Reflection](#reflection)<br>
6. [AI Statement](#ai-statement)<br>
7. [Reproduce My Work](#reproduce-my-work)<br>
8. [Limitations and Honest Notes](#limitations-and-honest-notes)<br>
9. [Glossary](#glossary)<br>
10. [Link to the Project Notebooks](#link-to-the-project-notebooks)<br>

---

## Projects Completed

Projects completed in this course:<br>

* Project 1 Chapter 1: Machine Learning Review<br>
* Project 2 Chapter 3: Classification<br>
* Project 3 Chapter 5: Support Vector Machines<br>
* Project 4 Chapter 6: Decision Trees<br>
* Project 5 Chapter 8: Dimensionality Reduction<br>
* Project 6 Chapter 10: Artificial Neural Networks<br>
* Project 7 Chapter 16: Natural Language Processing<br>

---

## Project Briefs

Each project is written up like a short business brief: the **problem**, what I **did**, the **outcome**, and the **risk or caveat** a manager should know. Click a project to expand it.<br>

<details>
<summary><b>Project 1 - Machine Learning Review: pricing homes from census data</b></summary>

**Business problem:** A real-estate analytics team wants a model that estimates the median house value of a California district.<br>
**Data:** California Housing, 20,640 districts, numeric features plus one categorical column (`ocean_proximity`).<br>
**What I did:**<br>

* Explored the data (histograms, geographic scatter plots, correlations) and found median income to be the strongest predictor.<br>
* Used a **stratified split on income categories** so the test set mirrors the real population.<br>
* Built one reusable `ColumnTransformer` / `Pipeline`: median imputation, one-hot encoding, scaling, ratio features, and K-Means cluster-similarity features for location.<br>
* Compared Linear Regression, Decision Tree, Random Forest and SVR, then tuned with `GridSearchCV` and `RandomizedSearchCV`.<br>
* Saved the final model with `joblib`.<br>

**Outcome:** The Random Forest cross-validated at an RMSE of roughly 46.9k versus about 69.8k for Linear Regression and about 66.4k for the Decision Tree. After tuning, the final test RMSE was about **41.6k** (95% confidence interval roughly 39.6k to 43.8k).<br>
**Risk:** The Decision Tree's training error was exactly zero, yet it generalized poorly. Never judge a model on the data it trained on.<br>

</details>

<details>
<summary><b>Project 2 - Classification: how good is a "5 detector" really?</b></summary>

**Business problem:** A document-scanning team needs to recognize handwritten digits and know how far to trust the system.<br>
**Data:** MNIST, 70,000 images (60,000 train / 10,000 test).<br>
**What I did:**<br>

* Trained `SGDClassifier` binary detectors for the digit 5 and for the digit 3.<br>
* Evaluated with 3-fold cross-validation, confusion matrices, precision, recall, F1, the precision/recall curve and ROC-AUC.<br>
* Compared against a `DummyClassifier` and a Random Forest.<br>

**Outcome:**<br>

| Model | Precision | Recall | F1 | ROC-AUC |
|-------|-----------|--------|----|---------|
| SGD, digit 5 | 0.837 | 0.651 | 0.733 | 0.960 |
| SGD, digit 3 | 0.911 | 0.655 | 0.762 | 0.960 |
| Random Forest, digit 5 | 0.990 | 0.873 | 0.927 | 0.998 |

**Risk:** The dummy model that never predicts "5" scores about 91% accuracy. Forcing 90% precision on the SGD model dropped recall to about 48%, so every threshold choice is a business decision about which mistake costs more.<br>

</details>

<details>
<summary><b>Project 3 - Support Vector Machines: identifying a wine's cultivator</b></summary>

**Business problem:** A producer wants to verify a wine's origin from its chemical analysis.<br>
**Data:** Wine dataset, 178 samples, 13 chemical features, 3 classes.<br>
**What I did:**<br>

* Trained a `LinearSVC`, saw a convergence failure, and traced it to unscaled features (even 1,000,000 iterations did not help).<br>
* Fixed it with a `StandardScaler` pipeline, compared a default `SVC`, and tuned an RBF SVM with `RandomizedSearchCV` over `C` and `gamma`.<br>
* Plotted actual versus predicted classes for the first 20 test samples.<br>

**Outcome:**<br>

| Model | Score |
|-------|-------|
| LinearSVC, unscaled | 91.0% (cross-validation) |
| LinearSVC, scaled | 97.7% (cross-validation) |
| Default RBF SVC, scaled | 97.0% (cross-validation) |
| Tuned RBF SVC | 99.3% cross-validation, **97.8% test** |

**Risk:** Heavy tuning made the cross-validation score a little optimistic compared with the test score, and the test set is only 45 samples, so small differences are not conclusive.<br>

</details>

<details>
<summary><b>Project 4 - Decision Trees: one smart tree versus a crowd</b></summary>

**Business problem:** A lender wants a transparent model, and wants to know whether an ensemble is worth the loss of simplicity.<br>
**Data:** Synthetic "moons" dataset, 10,000 samples, noise = 0.4.<br>
**What I did:**<br>

* Tuned a `DecisionTreeClassifier` with `GridSearchCV` (best: `max_depth=6`, `max_leaf_nodes=17`).<br>
* Built a Random Forest by hand: 1,000 trees, each trained on only 100 random samples, combined by majority vote.<br>
* Plotted the decision boundary.<br>

**Outcome:** Single tuned tree **85.95%**, average weak tree about 80.6%, majority vote of 1,000 trees **87.3%**.<br>
**Risk:** The tree is easy to explain to regulators, but the forest is harder to explain. Gaining about 1.3 percentage points costs interpretability, which may or may not be worth it.<br>
**Applications I wrote about:** credit risk and loan approval, and medical diagnosis and patient triage.<br>

</details>

<details>
<summary><b>Project 5 - Dimensionality Reduction: when does PCA actually help?</b></summary>

**Business problem:** Training on 784 features is slow. Can PCA (keeping 95% of variance) cut cost without hurting quality?<br>
**Data:** MNIST, plus a 5,000-image subset for visualization.<br>
**Outcome:**<br>

| Experiment | Before PCA | After PCA |
|------------|-----------|-----------|
| Random Forest training time | 1 min 6 s | 3 min 11 s (slower) |
| Random Forest accuracy | 97.05% | 94.88% (worse) |
| SGDClassifier training time | 3 min 14 s | 44.1 s (about 4.4x faster) |
| SGDClassifier accuracy | 87.4% | 89.59% (better) |

**Visualization comparison (5,000 images to 2D):** t-SNE about 1 min with the clearest clusters; PCA 0.25 s, LLE 3.3 s and LDA 1.4 s were quick but heavily overlapped; MDS took about 15 minutes with no payoff.<br>
**Risk:** PCA is not a universal speed-up. The same technique hurt one model and helped another, so it must be benchmarked per model.<br>

</details>

<details>
<summary><b>Project 6 - Artificial Neural Networks: a deep MLP with disciplined training</b></summary>

**Business problem:** Build a dependable image classifier and be able to show how it was trained.<br>
**Data:** MNIST via Keras, 55,000 train / 5,000 validation / 10,000 test, pixels scaled to 0 - 1.<br>
**What I did:**<br>

* Built a `Sequential` network: Flatten, Dense 300 (ReLU), Dense 100 (ReLU), Dense 10 (softmax), and drew the architecture with `visualkeras`.<br>
* Ran an exponential learning-rate sweep (growth factor 1.005). Loss blew up beyond about 0.6, so I trained at 0.3.<br>
* Used `EarlyStopping` (patience 20), `ModelCheckpoint` and `TensorBoard`, then reloaded the best checkpoint.<br>

**Outcome:** About 24 epochs of training, and a test accuracy of **97.64%** (loss 0.081).<br>
**Risk:** Training accuracy reached nearly 100% while validation loss crept up, which is a classic overfitting signature. That is exactly why early stopping and checkpointing matter.<br>
**Applications I wrote about:** credit scoring, churn prediction and demand forecasting in business; computer vision, NLP and recommendation systems in tech.<br>

</details>

<details>
<summary><b>Project 7 - Natural Language Processing: an SMS spam filter</b></summary>

**Business problem:** A telecom wants to block spam texts without blocking real messages.<br>
**Data:** UCI SMS Spam, 5,574 messages (stratified 80/20 split: 4,459 train / 1,115 test).<br>
**What I did:**<br>

* Plotted the class balance (ham versus spam) with a pie chart.<br>
* Preprocessed with NLTK: lowercase, `word_tokenize`, drop punctuation tokens, remove stopwords, lemmatize.<br>
* Built Bag-of-Words features (3,000 words) and trained a 32 - 16 - 1 network with Adam and binary cross-entropy (96,577 parameters).<br>
* Used `EarlyStopping` (patience 2, restoring the best weights); training stopped after 6 epochs.<br>
* Added a Graphviz pipeline diagram and a **Gradio** web app that scores any message you type.<br>

**Outcome:** **98.74% test accuracy**. For spam: precision 1.00, recall 0.91, F1 0.95 (966 ham and 149 spam messages in the test set).<br>
**Risk:** Perfect spam precision means no legitimate message was blocked, but recall of 0.91 means roughly 1 in 11 spam messages still gets through.<br>

</details>

---

## Skills Matrix

| Skill | P1 | P2 | P3 | P4 | P5 | P6 | P7 |
|-------|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Data cleaning and preprocessing | x | | x | | x | x | x |
| Feature engineering and scaling | x | | x | | x | x | x |
| Pipelines (`Pipeline`, `ColumnTransformer`) | x | | x | | x | | |
| Hyperparameter tuning | x | | x | x | | x | |
| Cross-validation | x | x | x | x | | | |
| Classification metrics (precision, recall, F1, AUC) | | x | | x | | | x |
| Ensembles and bagging | x | x | | x | | | |
| Dimensionality reduction | | | | | x | | |
| Neural networks (Keras) | | | | | | x | x |
| Training callbacks (early stopping, checkpoint, TensorBoard) | | | | | | x | x |
| Text processing (NLTK, Bag-of-Words) | | | | | | | x |
| Visualization | x | x | x | x | x | x | x |
| Model saving and simple deployment (`joblib`, Gradio) | x | | | | | | x |

---

## Debugging Log: Things That Went Wrong

Mistakes taught me more than the clean runs did. These are the ones I learned the most from:<br>

| # | What happened | What I learned |
|---|---------------|----------------|
| 1 | `LinearSVC` refused to converge, even at 1,000,000 iterations (Project 3) | The data was the problem, not the iteration count. SVMs need scaled features |
| 2 | PCA made the Random Forest about 3x slower and less accurate (Project 5) | Fewer features does not always mean faster trees, so always benchmark |
| 3 | Learning-rate sweep: loss shot up above about 0.6 (Project 6) | Choose a rate comfortably below the point where training diverges |
| 4 | Training accuracy near 100% while validation loss rose (Project 6) | Overfitting. Use early stopping and keep the best checkpoint |
| 5 | A Decision Tree with zero training error but weak cross-validation (Project 1) | Training error is not a measure of quality |
| 6 | 91% "accuracy" from a model that never predicts a 5 (Project 2) | Imbalanced data needs precision, recall and F1 |

---

## Reflection

### What I learned across all modules<br>

Project 1 gave me the full map: split carefully, build a pipeline, compare models, tune, and only then touch the test set.<br>
Project 2 reframed how I read results. A confusion matrix, precision, recall and F1 told a much more honest story than accuracy did.<br>
Projects 3 and 4 showed me two different philosophies: SVMs draw the best margin but are fussy about scale, while trees split on simple rules and become far stronger when many of them vote.<br>
Project 5 taught me to question "obvious" optimizations, because PCA sped up one model and slowed another.<br>
Project 6 taught me to train a neural network responsibly with a learning-rate search, callbacks and checkpoints, and Project 7 showed how text becomes numbers a neural network can use.<br>

### Skills I developed<br>

* **Data preprocessing:** imputation, encoding, scaling, stratified sampling, text cleaning, tokenization, stopword removal and lemmatization.<br>
* **Model tuning:** grid search, randomized search, learning-rate search, early stopping and dropout-style regularization thinking.<br>
* **Model evaluation:** confusion matrices, precision/recall/F1, ROC-AUC, RMSE with confidence intervals, and comparing training, validation and test results.<br>
* **Visualization:** decision boundaries, ROC and precision/recall curves, t-SNE plots, training curves, architecture diagrams, pie charts and flowcharts.<br>
* **Delivery:** saving models, building a Gradio demo, and writing results in plain language for non-technical readers.<br>

### How these projects prepare me for real-world ML tasks<br>

Real projects rarely fail because of the algorithm. They fail because of leaked test data, the wrong metric, an unscaled feature, or a model nobody can explain. Each project in this course trained me to catch one of those problems.<br>
The business framing, from loan approval to spam blocking to home valuation, taught me to translate a metric into a decision: which error is expensive, what is the trade-off, and what would I tell a stakeholder.<br>
I am now comfortable taking a messy dataset from exploration through a tuned, evaluated and demonstrable model.<br>

---

## AI Statement

I used **Google Gemini** as a support tool throughout this course, mainly as a tutor and a debugging partner, and I treated its output as a starting point to verify instead of an answer to copy.<br>
In the classification project, Gemini helped write the code for the digit-3 classifier and its evaluation (cross-validation, confusion matrix, precision, recall, F1 and ROC-AUC), so I could concentrate on interpreting the results.<br>
In the SVM project it explained terminology such as feature scaling and kernels and helped me investigate errors, and in the decision tree project it helped with plotting code for decision boundaries, decoding error tracebacks and clarifying bagging and splitting criteria.<br>
In the dimensionality reduction project it helped draft explanations and structure the code for manifold methods like LLE and MDS, and it helped me interpret the timing and accuracy numbers from my own runs.<br>
In the neural network project, Gemini helped me fix notebook errors, build the network visualization and get TensorBoard running, and in the NLP project it helped with the class distribution pie chart, the early-stopping callback, code fixes, concept explanations and the flowchart and training plots.<br>
In every case I ran the code myself in Colab, checked the outputs against what I had learned, and wrote the reflections in my own words.<br>

---

## Reproduce My Work

All notebooks were developed in **Google Colab** (Python 3). To run one yourself:<br>

1. Open the Drive folder linked below and open any notebook in Colab.<br>
2. Run the setup cells at the top. Most libraries are pre-installed in Colab.<br>
3. Install the extras if a cell complains:<br>

```bash
pip install scikit-learn pandas numpy matplotlib seaborn scipy
pip install tensorflow datasets nltk graphviz visualkeras gradio
```

4. Use *Runtime -> Run all*. Random seeds are fixed (for example `random_state=42`), so results should match closely.<br>

**Heads-up on run time:** the MDS cell in Project 5 takes about 15 minutes, and the Project 6 training run takes a few minutes on a CPU.<br>

---

## Glossary

| Term | Plain-English meaning |
|------|----------------------|
| **Precision** | Of everything I flagged, how much was actually right |
| **Recall** | Of everything that was actually positive, how much did I catch |
| **F1-score** | One number that balances precision and recall |
| **ROC-AUC** | How well a model separates classes across all thresholds |
| **Overfitting** | Memorizing training data instead of learning the pattern |
| **Cross-validation** | Testing on several held-out slices of the training data |
| **Ensemble** | Many models voting together |
| **PCA** | Compressing many features into a few that keep most of the variation |
| **Bag-of-Words** | Representing text as word counts |
| **Early stopping** | Halting training when validation performance stops improving |

---

## Link to the Project Notebooks

All seven project notebooks are in this public Google Drive folder:<br>

* [Link to Project on Google](https://drive.google.com/drive/folders/1uf9WFAFPNtclZKI1YXe9t1jKQi1ngiqJ?usp=sharing)<br>

---

**Sanak Bhargav Kukalakunta**<br>
*Applied AI Solutions for Business and Technology*<br>
