# Lab Sheet 03 – Developing a Tiny Transformer Language Model

## 1. Module Information
- **Module:** PUSL 3205 – Large Language Models and Generative AI
- **Lab Sheet:** 03
- **Topic:** Developing a Tiny Transformer Language Model
- **Programming Language:** Python
- **Dataset:** TinyStories (Hugging Face)

## 2. Introduction

This practical session focuses on developing a small Transformer-based language model using Python and the TinyStories dataset.

The main purpose is to understand the architecture of Transformer models and learn how language models predict the next token and generate text.

## 3. Objectives

- Understand the basic Transformer architecture.
- Load and explore the TinyStories dataset.
- Perform text preprocessing and tokenization.
- Prepare training data for next-token prediction.
- Build a Transformer language model.
- Train and evaluate the model.
- Generate stories using the trained model.

## 4. Dataset

**Dataset:** TinyStories

**Source:** Hugging Face

https://huggingface.co/datasets/roneneldan/TinyStories

The dataset contains short stories that can be used to train small language models.

## 5. Tasks and Implementation

### Task 01 – Load the Dataset
- Load the TinyStories dataset from Hugging Face.
- Explore the dataset.
- Display sample stories.
- Examine text length and structure.

### Task 02 – Preprocess the Text
- Select a small subset of stories.
- Tokenize the text at character level or using a tokenizer.

### Task 03 – Prepare Training Data
- Create input sequences.
- Create corresponding target sequences.
- Prepare data for next-token prediction.

### Task 04 – Build the Transformer Architecture
Implement the following components:

- Token embeddings.
- Positional embeddings.
- Masked multi-head self-attention.
- Feed-forward layers.
- Residual connections.
- Layer normalization.

### Task 05 – Initialize the Model
- Initialize Transformer parameters.
- Configure the loss function.
- Configure the optimizer.

### Task 06 – Train the Model
- Feed input sequences into the Transformer.
- Predict the next tokens.
- Calculate cross-entropy loss.
- Perform backpropagation.
- Update model parameters.

### Task 07 – Monitor Training
- Record training loss.
- Record validation loss.
- Plot loss curves across epochs.

### Task 08 – Evaluate the Model
- Calculate validation loss.
- Calculate perplexity.
- Evaluate next-token prediction performance.

### Task 09 – Generate Stories
- Provide a starting prompt such as "Once upon a time".
- Generate text using the trained Transformer model.

### Task 10 – Experiment with Model Settings
Change and observe the effects of:

- Number of Transformer layers.
- Number of attention heads.
- Number of training epochs.

Compare the effects on training loss and generated text.

### Task 11 – Save the Trained Model
Save the trained model parameters and configuration for future text generation.

### Optional Task – Build a Chat Window
Create a simple chat interface using Gradio.

## 6. Results and Evidence

Include screenshots of:

- Dataset loading and exploration.
- Text preprocessing and tokenization.
- Transformer architecture.
- Model training outputs.
- Training and validation loss graphs.
- Model evaluation results.
- Generated stories.
- Saved model files.
- Optional Gradio chat interface.

## 7. Learning Outcomes

After completing this practical session, I gained knowledge and practical experience in:

- Understanding Transformer architecture.
- Working with Hugging Face datasets.
- Text preprocessing and tokenization.
- Next-token prediction.
- Building and training Transformer models.
- Evaluating language models using loss and perplexity.
- Generating text using a trained language model.
- Experimenting with model hyperparameters.

## 8. Performance Discussion

Discuss the mechanisms used to improve model performance, including the effects of Transformer layers, attention heads, training epochs, and training settings.

## 9. Conclusion

This practical session provided hands-on experience in developing a tiny Transformer language model. It helped improve my understanding of how Transformer architectures process text, learn language patterns, predict the next token, and generate stories.

---

**Module:** PUSL 3205 – Large Language Models and Generative AI  
**Lab:** 03 – Developing a Tiny Transformer Language Model
