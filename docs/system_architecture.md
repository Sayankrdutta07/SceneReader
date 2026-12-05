System architecture

1. Description

SceneReader utilises a multi-modal system architecture.

The system comprises data handling, image, OCR and vision-language modules together with an evaluation element.

This system aims to explore the value that can be derived by a vision-language model from OCR information.

2. Elements

2.1 Data Handling

Imports and handles the TextVQA v0.5.1 data.

Inputs:

TextVQA training data annotations (JSON).

TextVQA validation data annotations (JSON).

Local image files.

Functions:

Import data annotations.

Handle local images.

Link image IDs to image file names.

Choose TextVQA validation examples.

2.2 Image Handling

Readies images for both OCR and vision-language model handling.

Functions:

Import images.

Convert to RGB format.

Resize images.

Validate image file-paths.

Library:

Pillow.

2.3 OCR Handling

Extracts text from an image.

Technology:

EasyOCR.

Exports:

Text content.

Confidence estimate.

Standardised box co-ordinates.

OCR data is held in an image ID linked cache.

2.4 OCR Visualisation

Visually highlights areas of text.

Boxes are drawn around text and confidence data is shown.

Technology:

Pillow ImageDraw.

Matplotlib and notebook visualisation functions.

2.5 OCR language handling

Creates a simple response by analysing commonalities between a question and the text extracted by OCR.

Factors informing the analysis include:

Common words.

OCR confidence.

Whether text has been successfully extracted.

This therefore acts as a baseline for further vision-language analysis.

2.6 Vision-Language model handling

Qwen2-VL-2B-Instruct is incorporated into the system.

Two different methods are used to handle vision-language models:

Direct vision-language model:

Image.

Question (natural language).

Vision-language model + OCR:

Image.

Question (natural language).

OCR data.

The vision-language model then produces concise model responses.

Whilst possible, the system takes advantage of GPU computation. If CUDA is not available then Qwen inference is bypassed and the system continues with OCR handling.

2.7 Evaluation

Evaluates system responses in relation to human TextVQA responses.

Vision-question-answering (VQA) style ‘soft’ accuracy is also computed. Summary evaluation information is produced.

Further evaluation includes:

OCR data referencing.

System decision to abstain from providing responses.

Analysis of unsuccessful responses.

Analysis of vision-language model errors.

2.8 Output handling

Experimental outputs are saved within the Kaggle working directory.

Exports comprise:

OCR data (JSON).

OCR data (CSV).

Validation example manifest.

System responses (CSV).

Evaluation summary.

Review list of unsuccessful responses.

Experiment log.

3. Workflow

The workflow is as follows:

Import TextVQA data and images.

Link image IDs to local image files.

Choose validation examples.

Handle images.

Run EasyOCR.

Save text and confidence information.

Produce OCR language responses.

Supply images and questions to the direct vision-language model.

Supply images, questions and OCR data to the vision-language model + OCR.

Evaluate system responses in relation to human responses.

Export unsuccessful responses together with evaluation information.

4. Architecture overview

TextVQA v0.5.1 data

|

+-------------------+

|          |

Annotations    Image files

|          |

+-------------------+

|

Data handling

|

Image ID linking

|

Pilot example selection

|

Image handling

|

+------------------+

|         |

EasyOCR     Original Image

|         |

+------------------+

|

OCR data

|

+------------------+

|         |

OCR language handling   OCR data referencing

|         |

+------------------+

|

OCR vision-language model

|

+------------------+

|         |

Generated responses

|

Direct vision-language model

|

Generated responses

|

Evaluation

|

+------------------------+

|            |

Accuracy      Failures    Data referencing review

|            |

+------------------------+

|

Output files

5. Technologies

Element	Technology

Language	Python

Notebook	Kaggle

Data	Pandas, NumPy

Images	Pillow

OCR	EasyOCR

Machine learning	PyTorch

Vision-language model	Qwen2-VL-2B-Instruct

Model handling	Hugging Face Transformers

Visualisation	Matplotlib

File types	JSON, CSV

6. Environment

The system is realised within a Kaggle Notebook.

Access to the data is via Kaggle input functions.

System outputs are saved within:

/kaggle/working/scenereader/outputs

GPU computation is utilised, if available, for model handling. Should CUDA be unavailable, the system will still continue with OCR handling and bypass Qwen model inference.

7. Design aspects

OCR and vision-language model handling are separated out within the system architecture.

This facilitates independent OCR analysis and enables direct and OCR enhanced vision-reasoning to be compared.

An image ID related cache is used to avoid redundant OCR handling.

JSON and CSV export files are used to export information for review and to ensure re-creation of work.

Furthermore, the modularity of the architecture means that OCR and/or vision-language models can be updated in the future without needing to re-design the whole system.

8. System scope

The present system is an experimental version which has been tested using a 24 example TextVQA validation example set.

At most 8 examples are analysed by the vision-language model.

Whilst the system is suitable for conducting comparative analysis, it is not currently a live system.
