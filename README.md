# 🏭 Manufacturing Output Predictor - Web Interface (Frontend)

**🌐 Live Web Application:** [https://manufacturing-website-mf8u.onrender.com/](https://manufacturing-website-mf8u.onrender.com/)

**⚙️ Live Backend API:** [https://manufacturing-api-am66.onrender.com/docs](https://manufacturing-api-am66.onrender.com/docs)

## 📌 Project Overview
This repository contains the **Frontend User Interface** for my final-year Data Science Capstone Project. 

While the heavy mathematical lifting (Machine Learning) is handled by a separate FastAPI backend, this Streamlit web application serves as the point of interaction for the end-user (e.g., a factory manager). It provides a clean, intuitive, and highly interactive dashboard to predict the hourly production (`Parts_Per_Hour`) of injection molding machines.

By separating the Frontend from the Backend, this project follows modern full-stack software architecture principles, ensuring the system is scalable and secure.

## ✨ Key Features
* **Manual Data Entry:** Users can input real-time machine settings (temperature, pressure, material grade, etc.) via web forms and dropdowns to get instant single-machine predictions.
* **Automated Data Formatting:** The frontend automatically gathers the user's inputs, formats them into a hidden Pandas DataFrame, and sends them securely over the internet to the cloud API.
* **Seamless API Integration:** Uses Python's `requests` library to communicate with the remote FastAPI server hosted on Render.
* **Error Handling:** Includes built-in checks and user-friendly error messages if the remote server is asleep or unresponsive.

## 🛠️ Technology Stack
* **Framework:** Streamlit (Python)
* **Data Handling:** Pandas, `io.BytesIO`
* **Network Requests:** Requests Library
* **Deployment:** Render (Cloud Hosting)

## 🔄 How the Full-Stack System Works
1. **User Interaction:** The user enters machine parameters on this Streamlit website.
2. **Data Transmission:** The website packages the data into a temporary CSV format in memory and sends a `POST` request to the FastAPI Backend.
3. **AI Processing:** The Backend (running a trained Scikit-Learn Linear Regression model) processes the data and calculates the predicted output.
4. **Result Display:** The website receives the JSON response from the API and displays the final predicted "Parts Per Hour" in a clean, visual metric box.
