#  Semantic Book Recommender – Powered by Hugging Face & FAISS

This project is a **semantic book recommendation system** built using **Hugging Face sentence-transformers**, **FAISS** for vector search, and a **Gradio** interface.

Users can enter a **natural language query** (like “a book about forgiveness”) and optionally filter results by **category** and **emotional tone** (happy, sad, suspenseful, etc.). The system returns the most semantically relevant books based on your input.

---

##  Key Features

-  **Semantic Search**: Retrieves books similar in meaning to the user's query using `all-MiniLM-L6-v2`.
-  **Emotion-Based Sorting**: Rank results based on emotions like joy, fear, or sadness using pre-scored data.
-  **Category Filtering**: Filter by genre or category.
-  **Interactive Web Interface**: Built with Gradio, easy to use and demo.

---

##  Tech Stack

-  **Python 3.11**
-  **Hugging Face Sentence Transformers**
-  **FAISS** – efficient local vector search
-  **Pandas** – data handling
-  **Gradio** – UI for live interaction


