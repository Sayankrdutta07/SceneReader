SceneReader Documentation

Welcome to the technical documentation for SceneReader.

SceneReader investigates visual text understanding and question answering by combining Optical Character Recognition with Vision-Language Models.

This directory contains the main project documentation.

Documentation Files

1. Project Proposal

File: project_proposal.md

Describes:

* Project overview.
* Problem statement.
* Objectives.
* Dataset.
* Proposed methodology.
* Technologies.
* Evaluation strategy.
* Expected outcomes.
* Project scope.

2. Methodology

File: methodology.md

Explains:

* Dataset preparation.
* Image processing.
* OCR extraction.
* OCR visualisation.
* Lexical baseline.
* Vision-language model integration.
* Evaluation metrics.
* Failure analysis.
* Reproducibility.

3. System Architecture

File: system_architecture.md

Documents:

* Main system components.
* Dataset management.
* Image-processing pipeline.
* OCR module.
* Vision-language inference.
* Evaluation module.
* Data flow.
* Technology stack.
* Execution environment.

Dataset

SceneReader uses TextVQA v0.5.1.

Official dataset source:

https://textvqa.org/download/

The dataset is not stored in this repository. It must be obtained separately and attached to the Kaggle Notebook.

Implementation

The primary implementation is available in:

../notebooks/SceneReader_Kaggle.ipynb

Experimental Outputs

Generated OCR records, predictions, evaluation summaries and failure-review files are organised under:

../outputs/

Project Team

* Sayan Kr Dutta
* Amal Siby
* Sandesh Hakkithimanahalli Premkumar

Experimental Status

The current implementation is an experimental prototype using a 24-example validation pilot.

Vision-language inference is limited to a maximum of eight examples.

Results should therefore be interpreted as preliminary findings rather than full-dataset benchmark results.
