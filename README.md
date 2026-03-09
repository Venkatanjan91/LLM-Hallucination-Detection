# LLM Hallucination Detection

A lightweight, proof-of-concept Python project designed to detect potential "hallucinations" (factual inaccuracies or missing key details) in Large Language Model (LLM) responses. This system cross-references generated text against a predefined set of ground-truth facts using string-matching and rule-based logic.

## 📌 Project Overview
LLMs can sometimes generate information that sounds plausible but is factually incorrect. The goal of this project is to build a rudimentary evaluation mechanism that flags these errors. By comparing an LLM's response to known facts, this script demonstrates the foundational concepts behind automated LLM output validation and fact-checking.

## 🚀 Features
* **Ground-Truth Fact Dictionary**: Uses a predefined set of known facts (e.g., Eiffel Tower height, Mount Everest location) as a benchmark.
* **Contradiction Detection**: Identifies when an LLM response contains specific incorrect keywords (e.g., claiming Mount Everest is in the "Alps").
* **Missing Information Detection**: Flags responses that fail to mention critical factual details or are too vague.
* **Automated Reporting**: Evaluates a batch of prompts/responses and exports a detailed summary report.

## 🛠️ Prerequisites
This project requires Python 3.x and relies on the `pandas` library for data manipulation.

    pip install pandas

## 💻 Usage

1. **Clone or Download the Repository:** Ensure you have the `LLM_Hallucination_Detection.ipynb` file on your local machine.
2. **Open the Notebook:** Launch Jupyter Notebook, Jupyter Lab, or upload the file to Google Colab.
3. **Run the Cells:** Execute the notebook cells sequentially. 
    * The script will initialize the mock LLM response data and the ground-truth dictionary.
    * It will iterate through the responses, applying the detection logic.
    * Finally, it will display a formatted DataFrame showing the results.
4. **View the Output:** The script automatically generates an output file named `llm_hallucination_detection.csv` in your working directory, containing the evaluation metrics.

## 🧠 How It Works (The Logic)
The core loop of the project relies on keyword analysis:
1. **Topic Inference**: The script scans the user prompt to identify the subject (e.g., "Mars").
2. **Fact Retrieval**: It pulls the corresponding ground-truth facts for that topic.
3. **Evaluation**: It converts the LLM response to lowercase and checks against specific hardcoded rules:
   * *Are there known false keywords?* (Triggers a contradiction flag).
   * *Are the essential true keywords missing?* (Triggers a missing details flag).
   * *Is the response unusually short?* (Triggers a vague response flag).

## 📄 Output Data Structure
The exported `llm_hallucination_detection.csv` contains the following columns:
* `prompt`: The user's original query.
* `llm_response`: The generated text being evaluated.
* `topic_checked`: The subject identified by the script.
* `ground_truth_fact`: The factual baseline used for comparison.
* `hallucination_detected`: A boolean (`True`/`False`) indicating if an error was found.
* `detection_reason`: A brief explanation of *why* it was flagged (e.g., "Missing key factual details").
