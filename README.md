# Helpmate AI Assistant 🤖

## Overview
The **Helpmate AI Assistant** aims to build a robust generative search system capable of answering questions based on the contents of a life insurance policy document. The system is designed using a Retrieval-Augmented Generation (RAG) approach, where we extract relevant text from a policy document, search for the most pertinent chunks based on a query, and then generate a final answer using a large language model (LLM). 

The entire system is built in a modular fashion, consisting of three main layers:
- Embedding Layer: Preprocessing, chunking, and embedding the text for efficient retrieval.
- Search Layer: Embedding queries, searching the ChromaDB vector database, and re-ranking results.
- Generation Layer: Constructing the final answer by prompting the LLM with context derived from the search results.

---
### Please refer the Helpmate_AI for the Project Documentation ### 🌟

`Helpmate_AI.pdf`

### Please refer the Jupiter notebook for the code ### 🌟

`Project.ipynb`

### Please refer the Screenshot of the output for the top 3 results of the user queries ### 🌟

- query_1_top_chunks.png
- query_2_top_chunks.png
- query_3_top_chunks.png

### Please refer the Screenshot of the output for the final answer to the user queries ### 🌟

- query_1_answer.png
- query_2_answer.png
- query_3_answer.png

## How to Run the Project ⚙️

### Step 1: Install Dependencies📜
Before running the script, install the necessary dependencies using the `requirements.txt` file.

pip install -r requirements.txt

### Step 2: Modify File Paths📜

Open the Python file `project.py` and change the path where the PDF file is stored. .
For example, modify this line to reflect the correct path to fetch the PDF:

PDF_PATH = "path/to/your/Principal-Sample-Life-Insurance-Policy.pdf"

Also change the path for fetching th openai key which you have,

key_file_path = "/content/drive/MyDrive/Upgrad-course/Code/openai_key.txt"

### Step 3: Run the Python Script📜

Once the dependencies are installed and the file paths are set correctly, you can run the script:

python project.py

