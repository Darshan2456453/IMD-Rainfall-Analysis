# 🌧️ IMD Rainfall Analysis using NetCDF Data

This project analyzes daily rainfall data from the **Indian Meteorological Department (IMD)** stored in NetCDF (`.nc`) format.  
The analysis computes and visualizes rainfall statistics at both **point scale** (user-provided latitude & longitude) and **gridded scale** (all India).  

---

## 📂 Project Structure
- `rainfall_analysis.ipynb` : Main Jupyter Notebook containing the full code.
- `requirements.txt` : Python dependencies needed to run the notebook.
- Data: Download from Google Drive (not stored on GitHub).

---

## 📊 Features
1. **Point-based rainfall analysis**
   - Extracts rainfall for a given latitude & longitude
   - Computes:
     - Annual precipitation
     - Monsoon (June–September) average rainfall
     - Annual maximum daily rainfall
   - Calculates statistics: Mean, Standard Deviation, Coefficient of Variation (CV)
   - Plots time-series trends

2. **Spatial (gridded) rainfall analysis**
   - Computes mean, std, CV for:
     - Annual rainfall
     - Monsoon rainfall
     - Annual maximum daily rainfall
   - Generates **contour maps** for visualization

---

## 📊 Example Outputs
- Annual rainfall time-series plots
- Monsoon rainfall time-series plots
- Contour maps showing rainfall patterns across India

---

## 📂 Data Access
The dataset (`.nc` files) is too large to host on GitHub.  
You can download it from Google Drive here:  
👉 [Download IMD Rainfall Data](https://drive.google.com/drive/folders/1-83GbIz0Eagv1ZZZOGv29IKppOAzaIKA?usp=drive_link)

After downloading, extract the files into a folder named `imd/` in the project directory:
