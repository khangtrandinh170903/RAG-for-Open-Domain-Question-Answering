# Retrieval-Augmented Generation (RAG) for Open-Domain Question Answering

This project utilizes **Python** to perform **Open-Domain Question Answering**, using the **REALM** model. **Fusion-in-Decoder** model is also implemented but is not ready to real-time Question Answering task yet. Details of the models can be seen in the Report folder, or through the repositories:

[Fusion-in-Decoder](https://github.com/facebookresearch/fid)
[REALM](https://github.com/google-research/language/blob/master/language/realm/README.md)

Project is run using **Kaggle**, using 2x T4 GPU. Further modification to the code is needed if wanted to run on different platform. 

## What is RAG?

**Retrieval-Augmented Generation (RAG)** is the process of optimizing the output of a large language model (LLM), so it references an authoritative knowledge base outside of its training data sources before generating a response.

RAG extends the already powerful capabilities of LLM to specific domains or an organization's internal knowledge base, all without the need to retrain the model.

![Capabilities of RAG models](image/image.png)

## What is GFLOP?

**GFLOP (Giga Floating-Point Operations Per Second)** is a measure of computer performance, especially in fields that require large-scale
numerical computations, such as scientific simulations and data analysis.
It indicates how many billion floating-point operations a computer can perform per second. Higher GFLOP/s typically means better performance, but also means higher computation complexity, and can be optimized through model architecture

## Datasets

**Natural Questions (NQ)** contains real user questions issued to Google search, and answers found from Wikipedia by annotators. NQ is designed for the training and evaluation of automatic question answering systems.

## How to run

You can either clone the repository, or access the src folder to retrieve the code. The code should be run on Kaggle, and has not been tested on other platforms.

For both codes, please enable T4 GPU using Settings - Accelerator - GPU T4 x2 before running the code.

## Results

![Accuracy and GFLOPS on REALM and Fusion-in-Decoder models](image/image-1.png)

![Question Answering Interface when running the REALM model](image/image-3.png)