SceneReader – Visual Text Understanding

Introduction

SceneReader provides a visual question-answering solution that understands and makes sense of text found in images.

Whilst many images include text such as labels, adverts, signage and packaging, current computer vision systems may struggle to understand this text even though they may recognise objects within images.

SceneReader integrates Optical Character Recognition and Vision-Language Modelling to overcome these issues. SceneReader explores how text understanding and computer vision can be used together to improve responses to natural language questions.

Problem

In addition to object recognition, further processing is required to enable text within images to be understood.

Text varies in font, position, size, can be in poor light and may also be present on various backdrops. Although OCR can recognise text in images, it may be inaccurate and so influence any later question answering functionality.

Likewise, although Vision-Language Models can understand and analyse images, they may not pick-up on small or hard to read text.

SceneReader explores how:

Computer vision and OCR can be employed together to respond to questions relating to text in real world images.

Objectives

To:

Identify and extract text within real world images.

Link identified text to an associated image.

Understand natural language questions concerning image content.

Enable direct VLM question answering.

Enable VLM question answering that is supported by OCR.

Compare question answering methods.

Conduct analysis of predictions using manually generated answers.

Investigate OCR inaccuracies, unsupported predictions and failures.

Assess the benefits and drawbacks of the developed solution.

Dataset

TextVQA v0.5.1 has been adopted for this project.

It comprises real world images together with natural language questions and manually generated answers.

The system utilises:

TextVQA training annotations.

TextVQA validation annotations.

Local copies of images.

A repeatable subset of 24 validation items, each of which has associated local image copies has currently been chosen for experimentation.

Due to both the large scale of the dataset and data distribution, it is not stored within the GitHub repository.

Dataset source:

https://textvqa.org/download/

Methodology

The system comprises:

1. Dataset loading.

2. Image and annotation cross-referencing.

3. Image pre-processing.

4. Text identification via OCR (EasyOCR).

5. Identification of text areas and associated confidence levels.

6. Lexical baseline question answering (based upon OCR).

7. Direct VLM question answering.

8. VLM question answering (with OCR support).

9. Prediction assessment (against manually generated answers).

10. Investigation of failures and visualisation of outcomes.

Technologies

Python

PyTorch

EasyOCR

Hugging Face Transformers

Qwen2-VL-2B-Instruct

Qwen-VL-Utils

NumPy

Pandas

Matplotlib

Pillow

Kaggle Notebooks

Assessment

Model predictions are compared against manually generated answers within TextVQA.

Assessment elements comprise:

Lexical baseline (OCR) question answering.

Direct VLM question answering.

VLM question answering (with OCR support).

Text area identification (via OCR).

Supporting evidence analysis.

Abstention.

Failure investigation.

Currently, 24 validation items are being assessed within this pilot. Within the developed system, no more than 8 items can be analysed using VLM inference.

Findings relate specifically to the pilot and do not therefore reflect overall dataset assessment outcomes.

Expected Outputs

This project will produce:

An image text identification solution.

Visualisation of areas of text identified by OCR.

Question answering functionality.

Analysis of contrasting question answering methods.

Exportable predicted outcomes and assessment summary.

Information outlining the constraints and failures of the solution.

Team

Sayan Kr Dutta

Amal Siby

Sandesh Hakkithimanahalli Premkumar

Scope

SceneReader specialises in analysing the text present within images and responding to relevant questions.

The developed prototype is for experimental research purposes. The extent of outcomes is affected by the scale of the pilot subset, OCR efficiency, model effectiveness and computer processing capacity.
