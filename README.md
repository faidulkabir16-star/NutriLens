# NutriLens

NutriLens is a machine learning project that finds the ingredients in a recipe written in plain English. Its larger goal is to use those ingredients to analyze nutrition and give personal dietary insights for obesity management.

**Status:** ingredient extraction works. Nutrition analysis and dietary insights are not in this repository yet.

## Example

Input:

> cook chicken with rice and add some tomatoes and salt. Fry with olive oil

Output:

```python
['chicken', 'rice', 'tomatoes', 'salt', 'olive oil']
```

## How it works

1. **Clean the data.** The FoodBase curated set has 1,000 recipes. Removing three with no ingredient list and one duplicate leaves 996.
2. **Label the words.** Each word is marked as the beginning of an ingredient (`B-ING`), inside one (`I-ING`) or outside (`O`).
3. **Train the model.** `bert-base-uncased` is fine-tuned to predict these labels, using 796 recipes for training and 200 for validation.
4. **Extract ingredients.** The trained model labels new text, and the labeled words are joined into a list of ingredients.

## Results

Scores for whole ingredients on the 200 validation recipes:

| Epoch | Precision | Recall | F1 |
|---|---|---|---|
| 1 | 0.917 | 0.912 | 0.914 |
| 2 | 0.932 | 0.919 | 0.925 |
| 3 | 0.927 | 0.921 | 0.924 |

These recipes were also used to choose the best epoch, and there is no separate test set. Results on other recipes may differ.

The model can still make mistakes. For example, it reads "chicken fried rice" as "chicken fried" and "rice", and "chicken salt" as one ingredient.

## Notebooks

All notebooks are in `ml/notebook/`.

| Notebook | Purpose |
|---|---|
| `01_Data_Preprocessing.ipynb.ipynb` | Clean the FoodBase data |
| `02_BIO_Tag_Creation.ipynb` | Create the word labels and match them to BERT tokens |
| `03_BERT_NER_Training.ipynb` | Train, evaluate and save the model |
| `04_BERT_NER_Training_Final.ipynb` | Reorganized version of the training notebook; it stops before the training step |
| `Load Trained Model.ipynb` | Load the saved model and try it on new text |

## Getting started

The notebooks were written for Google Colab with Google Drive. A GPU is recommended for training.

1. Create a folder named `Capstone` in your Google Drive.
2. Add the FoodBase data to it as `FoodBase_curated-2.xlsx`. The file needs these columns: `Recipe ID`, `Category`, `Full Text`, `Food Entities` and `Semantic Tags`.
3. Run notebooks `01`, `02` and `03` in order. The trained model is saved to `Capstone/bert_ner_model`.
4. Run `Load Trained Model.ipynb` and change the `text` value to try your own recipe.

The dataset and the trained model are not included in this repository.

## Tech stack

Python, pandas, NLTK, PyTorch, Hugging Face Transformers, scikit-learn, seqeval
