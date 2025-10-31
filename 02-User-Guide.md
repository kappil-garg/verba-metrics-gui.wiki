# User Guide

This guide walks you through the key features and workflows of **Verba Metrics GUI**, including text analysis, readability scoring, and machine learning model training.

---

## Application Layout

The main application window is organized into tabbed panels for easy navigation:

- **Text Analysis:** Input area, *Analyze* button, and results pane.  
- **ML Model:** Panels for training data input, model training/evaluation, and prediction.  
- **Menus & Toolbars:** Provide file actions, help, and about sections.

> Each module operates independently but shares underlying services for text processing and ML integration.

---

## Text Analysis Workflow

Perform quick linguistic and sentiment evaluations using the **Text Analysis** tab.

1. **Paste or Load Text File:** You can input raw text or import from a `.txt` file.  
2. **Click "Analyze":** The system performs several computations and displays results instantly:
   - **Basic Statistics:** word, sentence, character, and paragraph counts.  
   - **Sentiment Analysis:** overall sentiment label (positive/neutral/negative), numeric score, and confidence.  
     - Uses a *lexical-based algorithm* with negation handling and intensity modifiers.  
   - **Readability Metrics:**  
     - *Flesch Reading Ease* (0–100, clamped range).  
     - *Flesch–Kincaid Grade Level* for education-level interpretation.

> 📊 These metrics help assess tone, complexity, and overall readability of your text.

---

## Machine Learning Workflow

The **ML Model** tab allows you to train and evaluate supervised learning models using Weka.

1. **Prepare Training Data:** Define numeric features and target labels (e.g., sentiment categories).  
2. **Train Model:** Uses the `RandomTree` classifier for demonstration purposes.  
3. **View Evaluation Metrics:** Automatically performs 5-fold cross-validation and displays:
   - Accuracy  
   - Precision  
   - Recall  
   - F1-Score  
4. **Predict New Inputs:** Enter new text or features to generate predictions.  
   - Output includes predicted label, probability, and calibrated confidence.

> 🧠 Models and metadata are stored in-memory (H2), and can be re-trained as needed.

---

## Example Training Item (JSON Concept)

Below is a conceptual example of a single labeled training item:

```json
{
  "text": "Great product and very durable",
  "features": [0.75, 0.10, 0.15],
  "label": "positive"
}
```
This structure represents how raw text is transformed into feature vectors and associated with a classification label for model training.

You can view the sample datasets in the repository here: [Sample Datasets](https://github.com/kappil-garg/verba-metrics-gui/tree/main/docs/dataset)

---

## Next Steps

Continue exploring the [Architecture](https://github.com/kappil-garg/verba-metrics-gui/wiki/03-Architecture) page to understand the internal service flow, module design, and data handling pipeline.

---
