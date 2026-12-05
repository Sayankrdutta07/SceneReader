Methodology

Introduction

SceneReader utilises both Optical Character Recognition and Vision Language Models for question answering.

TextVQA v0.5.1 has been used as the basis for training and validation. This data is analysed alongside real world images which include text.

The methodology is broken down into sections: data preparation, and evaluation and analysis of failures.

Data Preparation

TextVQA training and validation files have been used as the data source.

These are imported and analysed within Pandas DataFrames.

Each file contains:

Question ID.

Image ID.

Question (text).

Reference answers (provided by humans).

Local stored images are mapped to image file names. The image IDs in the data are then cross-referenced with these image file names.

A consistent random seed value of 42 is used for generation of the validation sub-sample.

Up to 24 validation items are analysed, provided that local copies of the associated images exist.

Image Analysis

Pillow is used to import images.

Pre-analysis, images are reformatted to RGB. Images are also resized so that their longest side does not exceed 960 pixels. The images’ aspect ratio is preserved.

Such pre-processing optimises image analysis and maintains the visual detail relevant for text analysis.

Optical Character Recognition

EasyOCR is the main tool used to analyse text.

For each chosen image, the following is produced:

Recognised text.

Confidence level for the analysis.

Bounding box co-ordinates are expressed as a proportion of image width and height.

This standardises the representation of areas of text for varying image sizes.

OCR data is stored, indexed by image ID, to prevent re-analysis.

OCR data is then saved in both JSON and CSV file formats for further analysis.

OCR Display

Pillow image drawing tools are used to display the areas of recognised text.

Bounding boxes are displayed for areas of recognised text.

Recognised text, along with its confidence level, is shown.

This facilitates assessment of OCR effectiveness and enables analysis of any poor or partial text analysis.

OCR Word Analysis

An elementary OCR word analysis is undertaken.

Words from the question are analysed alongside words recognised in the relevant image.

Areas of recognised text are ordered according to both word intersection and OCR confidence level. The most highly-placed area is then taken as the base prediction.

This provides a basic point of comparison for assessing the suitability of text analysis for question answering.

Vision Language Model

Qwen2-VL-2B-Instruct is incorporated via Hugging Face Transformers.

The model is provided with an image together with a text question.

Two methods of model analysis are analysed:

7.1 Vision Language Model (VLM)

The model is given the original image and question. It then utilises its visual analysis skills in order to generate a response.

7.2 OCR-Enhanced VLM

The model is provided with:

Original image.

Text question.

OCR recognised text can provide supplementary text information that the model can consider when analysing a question.

Currently, at most 8 items are analysed using the VLM.

Evaluation

Generated predictions are analysed alongside the human reference TextVQA answers.

A soft accuracy score is computed in a similar way to Visual Question Answering (VQA) analysis; this is based on the extent of concordance with a range of reference answers.

Analysis is undertaken for:

OCR word analysis.

Vision Language Model (VLM).

OCR-enhanced VLM.

Further analysis comprises:

Number of areas of recognised text.

Proportion of times OCR information was relevant.

Abstention rate.

Analysis of errors made during modelling.

Examples where predictions failed.

Analysis is conducted for those analysis types and items for which predictions were generated.

Failure Analysis

Failure analysis is undertaken to analyse instances where inaccurate, partial or unjustified predictions are generated.

Possible causes for failure include:

Poor quality text (for example, lack of sharpness and/or low resolution).

Poor OCR analysis.

Partial text analysis.

Several areas of recognised text.

Unclear questions.

Misunderstandings regarding recognised text.

Unjustified model predictions.

A failure analysis CSV is produced to facilitate additional manual analysis.

Output

The following files are output by the implementation:

easyocr_regions.json

ocr_regions.csv

pilot_manifest.csv

pipeline_predictions.csv

pipeline_summary.csv

failure_review_queue.csv

run_record.json

These allow the experimental outputs to be retained and assist with both re-production and further analysis.

Reproducibility

A constant random seed is applied to sub-sampling.

Paths to data are identified from within the Kaggle input folder.

To optimise re-production, OCR results are stored.

The run record collates key information relating to the experiment. This encompasses data source information, sample size, modelling parameters, access to a GPU and output file names.

Methodological Constraints

The current implementation analyses a comparatively small number of items within the validation sub-sample.

Whilst a maximum of 8 items are analysed using the VLM, OCR analysis is undertaken for all items within the validation sub-sample where local copies of images exist.

Therefore, the current analysis should be viewed as experimental and not as complete benchmark analysis of TextVQA.

Further analysis should be undertaken using larger samples in order to assess fully the general effectiveness of the proposed system.
