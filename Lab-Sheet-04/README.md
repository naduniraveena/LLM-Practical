Lab Sheet 04 – Fine-Tuning an LLM using LoRA/QLoRA

Module Information

- Module: PUSL 3205 – Large Language Models and Generative AI
- Lab Sheet: 04
- Topic: Fine-Tuning an LLM using LoRA/QLoRA

Introduction

This practical focuses on fine-tuning a pre-trained Large Language Model (LLM) using Parameter-Efficient Fine-Tuning techniques such as LoRA and QLoRA.

In this practical, the Qwen2.5-0.5B-Instruct model is selected and adapted to work as a Sri Lankan Tourism Information Assistant using a custom question-and-answer dataset.

Objectives

- Understand the process of fine-tuning a pre-trained LLM.
- Explore LoRA and QLoRA techniques.
- Check GPU availability.
- Prepare a domain-specific question-and-answer dataset.
- Configure QLoRA using the PEFT library.
- Prepare a model for supervised fine-tuning.
- Compare the original model with the fine-tuned model.

Tools and Technologies

- Python
- Google Colab
- Hugging Face Transformers
- Hugging Face Datasets
- PEFT
- TRL
- Accelerate
- BitsAndBytes
- PyTorch

Practical Activities

1. Install Required Libraries

The required libraries were installed for the fine-tuning process:

- transformers
- datasets
- peft
- trl
- accelerate
- bitsandbytes

2. Check GPU Availability

GPU availability was checked using PyTorch.

Results:

- GPU Availability: GPU not available.
- GPU Name: Not detected.
- GPU Memory: Not available.

Observation:

The environment did not detect an available GPU. A GPU is useful for LLM fine-tuning because it accelerates model computations and helps handle large model parameters efficiently.

3. Select a Pre-trained Language Model

The following instruction-tuned causal language model was selected:

Selected Model:

`Qwen/Qwen2.5-0.5B-Instruct`

This model was selected for the Sri Lankan Tourism Information Assistant project.

4. Create a Custom Dataset

A custom question-and-answer dataset was created for the Sri Lankan tourism domain.

Dataset Information:

- Domain: Sri Lankan Tourism Information Assistant
- Total Questions: 30
- Training Samples: 27
- Testing Samples: 3
- Dataset Format: Hugging Face Dataset created from a list of question-and-answer dictionaries.

Example Question:

text
Where is Ella located?


Example Answer:

text
Ella is a beautiful tourist town located in the Badulla District of Uva Province in Sri Lanka.


The dataset contains tourism-related questions and answers about Sri Lanka.

5. Configure LoRA / QLoRA

The PEFT library was used to configure QLoRA for parameter-efficient fine-tuning.


The model configuration was completed successfully.

Configuration Result:

text
QLoRA configuration completed!


The model weights were loaded successfully during the configuration process.

6. Prepare the Fine-Tuning Trainer

Hugging Face TRL was used to prepare the supervised fine-tuning workflow.

The dataset preparation steps completed successfully:

- Adding EOS tokens.
- Tokenizing the training dataset.
- Building training labels.
- Truncating training examples.
- Preparing evaluation data.
- Creating the trainer.

Result:

text
Trainer created successfully!


Observation:

A warning indicated that no accelerator was available for the data loader. Therefore, GPU-based training was not available in the current environment.

7. Test the Original and Fine-Tuned Models

The original and fine-tuned models should be tested using the same questions.

Testing should include:

- Questions from the training dataset.
- Questions not included in the training dataset.

Compare the answers to identify improvements in Sri Lankan tourism-related responses.

Results and Observations
Model Information

| Item | Result |
|---|---|
| Selected Model | Qwen/Qwen2.5-0.5B-Instruct |
| Domain | Sri Lankan Tourism |
| Total Questions | 30 |
| Training Samples | 27 |
| Testing Samples | 3 |
| GPU Availability | Not available |
| Fine-Tuning Method | QLoRA |
| QLoRA Configuration | Completed |
| Trainer Creation | Successful |

Dataset Example

Question:

Where is Ella located?

Answer:

Ella is a beautiful tourist town located in the Badulla District of Uva Province in Sri Lanka.

Model Comparison

The original and fine-tuned models should be evaluated using the same test questions.

| Evaluation | Original Model | Fine-Tuned Model |

| Tourism-related knowledge | To be evaluated | To be evaluated |
| Answer relevance | To be evaluated | To be evaluated |
| Answer accuracy | To be evaluated | To be evaluated |
| Unseen question responses | To be evaluated | To be evaluated |

Note: Actual comparison results should be added after testing both models.

Screenshots

The following screenshots show the practical implementation:

1. GPU availability check.
2. Selected Qwen2.5-0.5B-Instruct model.
3. Custom Sri Lankan tourism dataset containing 30 questions.
4. Training and testing dataset split.
5. QLoRA configuration.
6. Model loading and trainer creation.
7. Dataset tokenization and preparation.

Learning Outcomes

After completing this practical, students should be able to:

- Understand LLM fine-tuning.
- Explain LoRA and QLoRA techniques.
- Prepare a domain-specific dataset.
- Select an instruction-tuned language model.
- Configure parameter-efficient fine-tuning.
- Prepare a supervised fine-tuning workflow.
- Evaluate and compare model responses.

Conclusion

This practical demonstrates the process of preparing a pre-trained Large Language Model for domain-specific fine-tuning using QLoRA.

The Qwen2.5-0.5B-Instruct model was selected and a custom dataset containing 30 Sri Lankan tourism-related questions and answers was prepared. The QLoRA configuration and trainer creation steps completed successfully.

The practical provided experience in dataset preparation, model configuration, and supervised fine-tuning workflows.


















