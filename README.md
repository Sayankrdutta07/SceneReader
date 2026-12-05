# SceneReader
### Visual Text Understanding and Question Answering

## Project Overview

SceneReader is a visual question-answering system designed
to understand text embedded in real-world images.

The system combines Optical Character Recognition (OCR)
with vision-language modelling to interpret image content
and answer natural-language questions.

## Objectives

- Detect text embedded in images.
- Extract text using OCR.
- Answer questions using visual and textual evidence.
- Evaluate answer accuracy.
- Analyse OCR errors and model limitations.

## Dataset

TextVQA v0.5.1

Dataset source:
https://textvqa.org/download/

The dataset is not included in this repository.
Users must attach the dataset separately through Kaggle.

## Technologies

- Python
- PyTorch
- EasyOCR
- Transformers
- Qwen2-VL
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Kaggle

## Project Structure

- docs: Project documentation
- notebooks: Implementation notebooks
- outputs: Evaluation results and generated outputs
- screenshots: Execution evidence
- team: Contributor information

## Team

- Sayan Kr Dutta
- Amal Siby
- Sandesh Hakkithimanahalli Premkumar

## Execution

Open the notebook in Kaggle.

Attach the TextVQA dataset and enable GPU acceleration
for vision-language model evaluation.

Install the required dependencies and execute
the notebook cells sequentially.

## Evaluation

The project evaluates OCR extraction, answer predictions,
and model performance against TextVQA annotations.

See the outputs directory for generated results.

## Limitations

Performance depends on image quality, OCR accuracy,
model capabilities and computational resources.
