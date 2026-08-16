# 🛒 Amazon Web Scraper

## 1. Project Title / Headline

### Amazon Web Scraper: Product Data and Price Tracking Using Python

A Python-based web scraping project that extracts product information from Amazon and stores the collected data in a CSV file for analysis and price tracking.

---

## 2. Short Description / Purpose

The **Amazon Web Scraper** is a beginner-friendly Python project designed to collect product information from an Amazon product page.

The scraper extracts important product details such as:

* 🏷️ Product Title
* 💰 Product Price
* 📅 Date of Data Collection

The extracted information is stored in a **CSV dataset**, which can be used for data analysis and tracking product prices over time.

---

## 3. Tech Stack

The project was built using the following tools and technologies:

* 🐍 **Python** – Main programming language used to build the scraper.
* 🌐 **Requests** – Used to send HTTP requests and retrieve web page content.
* 🥣 **BeautifulSoup** – Used to parse HTML and extract product information.
* 🐼 **Pandas** – Used for handling and organizing the scraped data.
* 📄 **CSV** – Used to store the extracted product information.

---

## 4. Project Features

* Extracts product information from Amazon.
* Collects product title and price.
* Records the date when the data is collected.
* Stores the extracted information in a CSV file.
* Supports price tracking and data analysis.
* Simple and beginner-friendly project structure.

---

## 5. Project Workflow

```text
Amazon Product Page
        │
        ▼
Send HTTP Request
        │
        ▼
Retrieve HTML Content
        │
        ▼
Parse HTML Using BeautifulSoup
        │
        ▼
Extract Product Title and Price
        │
        ▼
Create / Update CSV Dataset
        │
        ▼
Price Tracking and Data Analysis
```

---

## 6. Dataset

The scraped product data is stored in:

```text
AmazonWebScraperDataset_new.csv
```

The dataset can contain information such as:

| Product Title  | Price         | Date            |
| -------------- | ------------- | --------------- |
| Amazon Product | Product Price | Collection Date |

---

## 7. Project Structure

```text
Amazon-Web-Scraper/
│
├── amazon_web_scraper.py
├── AmazonWebScraperDataset_new.csv
└── README.md
```

---

## 8. How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Amazon-Web-Scraper.git
```

### Step 2: Open the Project Folder

```bash
cd Amazon-Web-Scraper
```

### Step 3: Install Required Libraries

```bash
pip install requests beautifulsoup4 pandas
```

### Step 4: Run the Python Script

```bash
python amazon_web_scraper.py
```

---

## 9. Future Improvements

* 📧 Add email alerts when product prices drop.
* 🔄 Automate data collection at regular intervals.
* 📊 Create price trend visualizations.
* 🖥️ Build an interactive dashboard.
* 🔍 Track multiple Amazon products.
* 💾 Store data in a database instead of a CSV file.

---

## 10. Learning Outcomes

Through this project, I learned:

* Web scraping using Python.
* Sending HTTP requests.
* Parsing HTML using BeautifulSoup.
* Extracting specific data from web pages.
* Working with CSV files.
* Basic data collection and analysis.

---

## 👨‍💻 Author

**Bhuvan**

Python • Web Scraping • Data Analysis
