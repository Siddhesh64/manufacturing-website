# 🏭 Manufacturing Output Predictor - Frontend Web App

**Live Website Link:** [https://manufacturing-website-mf8u.onrender.com/](https://manufacturing-website-mf8u.onrender.com/)

## 📌 Project Overview
This is the Frontend User Interface (UI) for my final-year Data Science Capstone Project. 

While the heavy Machine Learning calculations are handled by a separate cloud API, this website provides a clean, easy-to-use interface for factory managers and operators. It allows users to easily interact with the AI without needing to write any code or understand complex API testing tools.

**Note:** This frontend connects directly to my Backend Machine Learning API, which is hosted separately. 

## ✨ Key Features
* **Two Ways to Input Data:** Users can either upload a bulk `CSV` file of machine data, or use the interactive web form to type in the settings for a single machine.
* **Automatic Data Formatting:** The website secretly takes the manual form data, converts it into a digital CSV file in the background, and sends it to the API.
* **Real-Time API Communication:** Uses Python's `requests` library to send data securely across the internet to the cloud API and wait for the prediction.
* **Dynamic Visualization:** Displays the AI's predictions in a clean Pandas dataframe and automatically draws a trend graph of the production output.

## 🛠️ Technology Stack
* **Web Framework:** Streamlit (Python)
* **Data Handling:** Pandas, io
* **Network Communication:** Requests
* **Cloud Hosting:** Render

## ⚙️ How It Works (The Architecture)
1. **User Action:** The user inputs machine parameters (like Temperature, Pressure, Cycle Time) on this Streamlit website.
2. **The Request:** The website packages this data and sends a secure `POST` request over the internet to my FastAPI backend.
3. **The Brain:** The FastAPI backend receives the data, cleans it, and runs it through the trained Linear Regression model to predict the `Parts_Per_Hour`.
4. **The Response:** The backend sends the predicted number back to this website.
5. **The Display:** The website instantly displays the result to the user in a beautiful format.

