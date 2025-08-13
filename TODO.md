## Backlog

### Feature: On-Demand Summarization

- due: 2025-10-15S
- workload: Normal
- defaultExpanded: false
- steps:
    - [ ] Add a "Summarize" button/link to the Jinja2 report template.
    - [ ] Create a new FastAPI endpoint `/summarize` that accepts an email or log ID.
    - [ ] Implement logic to call a small, fast local LLM (e.g., Phi-3) with a summarization prompt.
    - [ ] Display the generated summary on a simple results page or via an API response.

### Enhancement: Advanced Web UI

- due: 2025-11-01
- workload: High
- defaultExpanded: false
- steps:
    - [ ] Design a simple dashboard layout.
    - [ ] Add a page to view and search all `processing_log` entries.
    - [ ] Create data visualization for model accuracy and category distribution.
    - [ ] Implement a button in the UI to trigger the `retrain_model.py` script.

### Enhancement: Sorter & Data Processing

- due: 2025-11-15
- workload: Normal
- defaultExpanded: false
- steps:
    - [ ] Modify the classifier to also return a confidence score with its prediction.
    - [ ] Implement logic to flag emails below a confidence threshold for manual review.
    - [ ] Integrate a library like `pdfplumber` to extract text from simple PDF attachments.

## To Do (This Sprint)

### Setup: Environment & Configuration

- due: 2025-08-20
- workload: Low
- defaultExpanded: true
- steps:
    - [ ] Initialize project directory and Python virtual environment.
    - [ ] Create `requirements.txt` file and add initial dependencies.
    - [ ] Create `.env.template` and `.env` files for credential management.
    - [ ] Write `config.py` to load environment variables.

### Setup: Task Automation & Database

- due: 2025-08-22
- workload: Low
- defaultExpanded: false
- steps:
    - [ ] Create `Makefile` with targets for `install`, `init-db`, and `lint`.
    - [ ] Write `init_db.py` script to create the SQLite database and `processing_log` table.
    - [ ] Run `make init-db` to create the initial database file.

### Phase 1: LLM Labeling Engine

- due: 2025-08-30
- workload: High
- defaultExpanded: false
- steps:
    - [ ] Write script to connect to email accounts (start with one, e.g., Gmail).
    - [ ] Implement logic to fetch a large batch of existing emails.
    - [ ] Create a function to format the email content into a prompt for the LLM.
    - [ ] Implement the API call to the local Ollama server.
    - [ ] Write the output (email content + LLM label) to `training_data_v1.csv`.
- description:
    ```md
    This is the core data generation step. The goal is to create a high-quality dataset that will serve as the foundation for our lightweight classifier.
    ```

### Phase 2: Classic Classifier Training

- due: 2025-09-05
- workload: Normal
- defaultExpanded: false
- steps:
    - [ ] Write a script to load the `training_data_v1.csv` using pandas.
    - [ ] Create a `scikit-learn` Pipeline with `TfidfVectorizer` and `LogisticRegression`.
    - [ ] Train the pipeline on the loaded data.
    - [ ] Save the trained model pipeline to `email_classifier_v1.joblib`.

### Phase 3: Real-Time Sorter

- due: 2025-09-12
- workload: Normal
- defaultExpanded: false
- steps:
    - [ ] Write the main script that loads the `.joblib` model.
    - [ ] Implement the loop to check for new emails periodically.
    - [ ] Add logic to use the loaded model to predict the category of new emails.
    - [ ] Implement the function to move/label the email based on the prediction.
    - [ ] Integrate the SQLite logging function to record every action.

## In Progress

## Testing/Review

## Done

### Planning: Project Definition

- due: 2025-08-13
- workload: Low
- defaultExpanded: false
- steps:
    - [x] Define project scope and core functionalities.
    - [x] Decide on a hybrid ML strategy.
    - [x] Outline the reporting and correction workflow.
    - [x] Analyze and select the complete technology stack.
