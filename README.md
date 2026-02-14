# MLOps Lab: FastAPI Implementation for Customer Segmentation

## 📌 Project Overview
This repository contains a modified implementation of the FastAPI lab. Instead of a generic "Hello World" or toy example, I have implemented an **RFM (Recency, Frequency, Monetary) Classification API**. 

This API allows a user to input customer transaction behavior and receive a predicted customer segment (e.g., "Champion," "High Value," or "Standard").

## 🛠️ Modifications Made
To meet the assignment requirements, I made the following changes from the original lab repository:
1.  **Custom Dataset/Logic:** Replaced the default logic with a custom RFM segmentation model based on my Data Analytics Engineering projects.
2.  **Data Validation:** Implemented `Pydantic` models to ensure `recency`, `frequency`, and `monetary` values are validated before processing.
3.  **Custom Infrastructure:** Configured the server to run on a non-default port (`8001`) and integrated `nest-asyncio` to allow the API to run directly within a Jupyter Notebook environment.
4.  **Interactive Documentation:** Customized the FastAPI metadata (Title and Description) to reflect this specific assignment.

## 🚀 How to Run
1. **Open the Notebook:** Open `FastAPI_RFM_Lab.ipynb` in Jupyter Notebook or Google Colab.
2. **Install Dependencies:**
   ```bash
   pip install fastapi uvicorn nest-asyncio requests
