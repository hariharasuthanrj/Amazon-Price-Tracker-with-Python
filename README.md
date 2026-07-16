# Amazon-Price-Tracker-with-Python

## Project Overview

Monitoring product prices manually can be time-consuming, especially when waiting for the best deal. In this project, I built an automated Amazon Price Tracker using Python to scrape product information, monitor price changes, and store historical pricing data.

The application extracts a product's title and current price from an Amazon product page, saves the information into a CSV file with timestamps, and is designed to run automatically at scheduled intervals. An optional email notification feature is also included to alert users when the product price drops below a specified threshold.

This project was inspired by Alex The Analyst's Python Web Scraping tutorial. I recreated the project while understanding the concepts behind web scraping, automation, and data collection.

---

## Project Objective

The objective of this project is to:

- Automate Amazon product price tracking
- Extract product details from a live webpage
- Store historical price data
- Automate recurring price checks
- Demonstrate Python web scraping and automation techniques

---

## Dataset

The project collects live product information from Amazon, including:

- Product Title
- Product Price
- Date of Collection

Each execution appends a new record to the dataset, allowing historical price tracking over time.

---

## Tools & Libraries Used

- Python
- BeautifulSoup (bs4)
- Requests
- Pandas
- CSV
- Datetime
- Time
- SMTP (Email Notifications)

---

## Project Workflow

### 1. Web Page Request

Connected to an Amazon product page using the Requests library while passing browser headers to simulate a real user request.

---

### 2. Data Extraction

Used BeautifulSoup to parse the webpage and extract:

- Product Title
- Product Price

The extracted information was cleaned to remove unnecessary spaces and formatting.

---

### 3. Data Cleaning

Prepared the scraped data by:

- Removing currency symbols
- Trimming unwanted whitespace
- Formatting the extracted values
- Preparing the data for storage

---

### 4. Store Historical Data

Created a CSV file containing:

- Product Title
- Product Price
- Date Collected

Every execution appends a new record, creating a historical dataset for future analysis.

---

### 5. Automation

Encapsulated the scraping logic inside reusable Python functions and automated the process to run at regular intervals using Python's `time` module.

---

### 6. Price Drop Notification

Implemented an optional email notification feature using Python's SMTP library to notify users whenever the product price falls below a predefined threshold.

---

## Python Concepts Demonstrated

- Web Scraping
- HTTP Requests
- HTML Parsing
- BeautifulSoup
- Data Cleaning
- Data Collection
- CSV File Handling
- Functions
- Automation
- Scheduling
- Email Automation

---

## Key Features

- Automated Amazon product price tracking
- Live product information scraping
- Historical price logging
- Automated recurring execution
- CSV data storage
- Optional email notifications
- Reusable Python functions
- Foundation for future price trend analysis

---


## Skills Demonstrated

- Python Programming
- Web Scraping
- Data Collection
- Data Cleaning
- BeautifulSoup
- Requests
- Pandas
- CSV File Handling
- Automation
- Scheduling
- Email Automation
- Analytical Thinking

---

## Learning Outcomes

Through this project, I strengthened my understanding of Python by combining web scraping, automation, and data collection into a practical application. I gained hands-on experience working with HTTP requests, parsing HTML using BeautifulSoup, cleaning scraped data, storing it in CSV format, and automating repetitive tasks. This project also improved my understanding of writing reusable functions and building simple automation workflows that solve real-world problems.

---

## Future Improvements

- Track multiple Amazon products simultaneously
- Store price history in a SQL database
- Visualize price trends using Matplotlib or Power BI
- Schedule automatic execution using Windows Task Scheduler or Cron Jobs
- Add support for multiple e-commerce websites

---

## Repository Highlights

- Automated Web Scraping using Python
- BeautifulSoup for HTML Parsing
- Historical Price Tracking
- CSV Data Storage
- Automation with Python
- Optional Email Notifications
- Real-World Data Collection Project
