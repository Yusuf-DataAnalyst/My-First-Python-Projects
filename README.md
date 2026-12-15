# 📊 My Python Data Analysis & Automation Projects

This repository serves as a showcase for my initial journey into Python programming. Every project here was conceptualized, coded, and tested entirely on a **mobile device** using Pydroid 3, reflecting my deep commitment to learning despite hardware limitations. These projects demonstrate my progression from basic scripting to creating practical tools that solve real-world problems.

---

## 🚀 Projects Portfolio

###  El Prince Kitchen Management System (`elprince_kitchen_system.py`) 👨‍🍳
El Prince Kitchen Management System
​Overview
A practical Python tool I built while working at "El Prince" restaurant during the busy Ramadan rush.
​The Problem: During peak hours before Iftar, estimating how much rice to cook and when to start preparation often led to delays or food waste.
​How It Works: Based on the expected number of customers and the remaining time before Iftar, the script calculates the required number of rice pots and suggests the exact time to start cooking.
​What I Learned: This project taught me how to turn a real-life operational problem into a simple automated solution using Python.

### El Prince Kitchen System:
![Kitchen Result](El_Prince.png)




###  Sales Analysis & Optimization Tool (`sales_analysis.py`) 📈
Sales Analysis & Optimization Tool
​Overview
An automated data-processing utility designed to replace manual sales tracking with a streamlined, analytical workflow. This tool transforms raw transaction inputs into meaningful business intelligence, allowing for rapid performance assessment and data-driven decision-making.

​Core Capabilities & Value Proposition
​Automated Revenue Analytics: Processes product-level input to generate total revenue metrics instantaneously, reducing manual calculation errors.
​Performance Metrics & Trend Identification: Features a "King of Sales" algorithm that automatically identifies high-performing products, providing immediate insights into inventory demand and profit drivers.

​Decision Support: Delivers summarized output that facilitates smarter inventory management and strategic stocking decisions, helping businesses focus on high-value product lines.

![Sales Result](sales_result.jpg)



###  Asset Goal & Investment Calculator (`asset_calculator.py`) 🏦
Asset Goal & Investment Projection Engine
​Overview
A sophisticated financial modeling utility developed to bridge the gap between personal savings and long-term asset acquisition. By leveraging complex computational logic, this tool simulates future growth scenarios, enabling users to make informed, data-driven decisions regarding their investment strategies and timelines.

​Core Capabilities & Value Proposition
​Multi-Variable Financial Modeling: Integrates critical variables including monthly salary, investment ratios, expected annual return rates, and asset price appreciation (inflation) to provide a comprehensive financial trajectory.

​Time-to-Goal Estimation: Features a robust calculation engine that determines the exact duration (years and months) required to reach a specific financial milestone, providing users with a realistic roadmap toward their objectives.
​Inflation & Purchasing Power Analysis: Unlike basic savings calculators, this tool factors in the annual increase in asset prices. By comparing total savings against the projected future cost of the asset, it provides a highly accurate "purchasing power" assessment.

​Strategic Planning Support: Empowers users to run "what-if" scenarios by adjusting input parameters, facilitating a better understanding of how different saving rates or market returns impact the feasibility of major life goals.

### Asset Goal Calculator: 
![Asset Result](AssetGoalCalculator.jpg) 


5️⃣ Automated File Organizer (`file_organizer.py`)

Automated File Organizer
​An automated Python script designed to clean, sort, and manage cluttered directories by filtering and moving files into specific folders based on their extensions.

​As a Data Analyst, keeping data environments structured is essential. This project automates the initial Data Triage and file organization process, saving time and establishing a reliable pipeline before the data extraction and transformation (ETL) phases.

​ Logic & Workflow
​The script executes through three logical phases:
​Directory Scanning: It reads the specified path and gathers a comprehensive list of all contained files using the os module.
​Directory Creation: It checks for the existence of target folders (csv_files, image_files, text_files). If they do not exist, it dynamically creates them.
​File Sorting & Routing: It loops through each file, identifies its format (e.g., .csv, .png, .txt), and safely transfers it to its designated folder utilizing the shutil library.
​ Key Features
​Dynamic Folder Checking: Prevents script crashes by verifying folder existence before creation.
​Automated File Routing: Uses conditional logic to sort files instantly.

​Robust Path Handling: Implements os.path.join to ensure cross-platform compatibility and avoid path string syntax errors.
​Streamlined Efficiency: Eliminates manual file sorting, allowing more focus on core data analysis tasks.




### file organizer :
![file organizer](file_organizer.png) 

________________________________________________________________-


------------

# 7️⃣ US Companies Web Scraper

A robust Python script designed to extract, clean, and structure data regarding the largest companies in the United States by revenue from Wikipedia. This project demonstrates end-to-end data collection (Web Scraping), handling HTTP request headers, data cleaning, and structured storage using Pandas.

## Features
* **Request Simulation:** Implements custom User-Agent headers within the Requests library to bypass automated bot detection and ensure stable connection with the server.
* **HTML Parsing:** Utilizes BeautifulSoup to navigate the HTML DOM structure and precisely target the desired data tables.
* **Data Cleaning:** Trims whitespace and handles newline characters dynamically using text manipulation methods.
* **Structured Export:** Processes the extracted rows into a Pandas DataFrame and exports the final dataset into a clean CSV file.

## Tech Stack
* **Language:** Python
* **Libraries:** Requests, BeautifulSoup4, Pandas
* **Environment:** Jupyter Notebook

## Code Workflow
1. **HTTP Request:** Sent a GET request to the Wikipedia URL with a browser-impersonating User-Agent header.
2. **Parsing:** Parsed the raw HTML content using the BeautifulSoup HTML parser.
3. **Extraction:** Targeted the specific table attributes (`wikitable sortable`) to fetch table headers (`<th>`) and table rows (`<tr>`).
4. **Data Structuring:** Iterated through the row cells (`<td>`), cleaned the text formatting, and dynamically appended them into a Pandas DataFrame.
5. **Storage:** Saved the structured dataset locally as a CSV file while disabling the default DataFrame index column.

## Output
The project generates a structured `companies.csv` file containing the following features:
* Rank
* Name
* Industry
* Revenue (USD billions)
* Employees

![USA Scraping](USA_Scraping.png)
![web scraping](USA_Scraping2.png)

---

## 🛠️ Technical Foundation
* **Programming Language:** Python 3
* **Primary Environment:** Pydroid 3 (Mobile Development) & Laptop (Post-Development)
* **Core Skills:** Algorithmic logic, data input/output handling, automated conditional alerts, and financial modeling.
* **Professional Goal:** To transition my analytical mindset into a full-time Data Analysis career, leveraging my ability to build automated solutions from scratch.
