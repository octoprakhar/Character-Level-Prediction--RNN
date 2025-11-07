# RNN From Scratch – Character-Level Sequence Prediction

## Overview

This project implements a **Recurrent Neural Network (RNN)** **from scratch using only NumPy** to predict the **next character in a sequence**.

The primary goal of this project was not just performance, but **understanding the limitations of vanilla RNNs** — especially why they struggle with long-term memory — and appreciating why **LSTMs** were introduced.

By manually building the RNN’s recurrent computations, this project provides an in-depth understanding of how sequential models process temporal data step-by-step.

---

## Project Highlights

* Implemented a **Recurrent Neural Network (RNN)** **entirely from scratch** using NumPy.
* Manually built **forward propagation** through time for sequence inputs.
* Explored how **gradient flow and context length** affect learning.
* Demonstrated the RNN’s inability to maintain context over long sequences — leading to loss of prediction accuracy.
* Used this project as a **conceptual bridge** to understanding **why LSTMs are necessary** for advanced sequence modeling.

---

## Tech Stack

* **Language:** Python
* **Library:** NumPy only
* **Environment:** Jupyter Notebook

---

## How It Works

**1. Dataset Preparation**
A simple character-level dataset is created — sequences of text where the task is to predict the **next character** given previous ones.

**2. Model Architecture**
The custom RNN includes:

* **Weight matrices** for input-to-hidden and hidden-to-hidden connections
* **Activation function:** `tanh`
* **Manual hidden state updates** across time steps
* **Output layer** converting hidden states to predictions

**3. Training Process**
The network processes character sequences, updating hidden states at each time step and attempting to minimize prediction error.

**4. Evaluation**
Due to the RNN’s limited ability to remember long-term context, predictions degrade as sequence length increases — clearly illustrating the **vanishing gradient problem** and **short-term memory limitation**.

---

## Sample Concept

**Input:** `hel`
**Predicted Next Character:** `l` (sometimes incorrect due to short context retention)

**Input:** `wor`
**Predicted Next Character:** `l` or `d` (model confusion demonstrates lack of context memory)

---

## Learning Outcomes

* Deep practical understanding of **how RNNs process sequences**.
* Clear insight into **why LSTMs and GRUs outperform RNNs** in long-term sequence modeling.
* Strengthened grasp of **temporal dependencies**, **gradient flow**, and **sequence modeling fundamentals**.
* Appreciation for the evolution from **basic RNNs → LSTMs → Transformers**.

---

## Key Takeaway

> “I built this project not to get perfect results, but to understand **why RNNs fail** — and how that failure inspired the creation of **LSTMs**.”

---

## Future Directions

* Extend this implementation to a **trainable LSTM** (next project in series).
* Add **loss visualization** and **sample text generation** for better interpretability.
* Compare performance between **RNN**, **LSTM**, and **GRU** using the same dataset.

---

## Author

**Prakhar Pathak**
Machine Learning Enthusiast & Developer

---

## Run It Yourself

```
# Clone the repository
git clone https://github.com/yourusername/RNN-From-Scratch.git
cd RNN-From-Scratch

# Open the notebook
jupyter notebook rnn_predict_character.ipynb
```

---

## License

This project is open-source under the **MIT License**.
You are welcome to use or modify it for educational and research purposes.
