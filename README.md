<h1> Netflix-Web-Scraping</h1>
<h2><A web Scraping project using python</h2>
<h2>Netflix Originals Web Scraping Project</h2>
  <br>
This project demonstrates web scraping using Python to extract data about Netflix Original programs from Wikipedia. The scraped data can be used for analysis, visualization, or further processing.

<h2>Project Overview</h2>
Scrapes original content listings from Wikipedia<br>

Uses Python libraries like urllib, BeautifulSoup, and pandas<br>

Parses HTML content to extract structured data<br>

Cleans and stores the data in a structured format (DataFrame / CSV)<br>

<h1>Tech Stack & Libraries</h1>

Python 3.x<br>
BeautifulSoup4 — For parsing HTML<br>
urllib.request — For fetching web page content<br>
pandas — For data cleaning and analysis<br>


<h1> Project Structure</h1>
Netflix_originals.ipynb  <br>
README.md       <br>

<h1>📊 Sample Data Extracted</h1>
Title	Genre	Premiere Date<br>
Stranger Things	Sci-Fi	July 15, 2016<br>
The Witcher	Fantasy	December 20, 2019<br>
Lupin	Mystery	January 8, 2021<br>

<h1>💡 What You’ll Learn</h1>
1.Basics of Web Scraping with Python<br>
2.Navigating and parsing HTML using BeautifulSoup<br>
3.Extracting data from Wikipedia<br>
4.Data cleaning with pandas<br>
5.Ethical considerations in scraping<br>


Web scraping in Python is the automated process of using Python scripts to fetch web pages and extract specific data from them, such as product prices, news headlines, or contact details. Instead of manually copying and pasting information, a Python program reads the underlying code of a website and saves the structured data into a usable format like a CSV file or database.

How It Works

Web scraping typically follows three steps:
1. Fetch. Your script sends an HTTP request to a website's server to download the raw HTML code of the page.
2. Parse. The script searches through the downloaded HTML tags (like div or table or h1) to isolate the exact text or links you want.
3. Store. The extracted information is cleaned and exported to a file (CSV, JSON, Excel) or a database.

Popular Python Scraping Tools

Python is the most popular language for scraping because it offers specialized libraries for different types of websites:

• Requests — Sends HTTP requests to download static web pages quickly.

• Beautiful Soup — Parses raw HTML and XML into a searchable tree, making it easy to pull out specific elements. Several users on r/learnpython note that pairing requests with BeautifulSoup is the best starting point for beginners tackling simple, static sites.

• Playwright & Selenium — Automate real web browsers. These are necessary when scraping modern websites that load their content dynamically using JavaScript.

• Scrapy — A full-featured framework built for large-scale crawling across thousands of pages asynchronously.

Common Uses & Best Practices

• Use cases. People use web scraping for e-commerce price monitoring, market research, aggregating job listings, and gathering datasets for machine learning.

• Etiquette and legality. Always check a website's robots.txt file and Terms of Service before scraping. Scraping publicly available data is generally legal, provided you do not bypass login walls, violate copyright laws, or overload a site's servers with too many rapid requests.

<h1>⚖️ Disclaimer</h1>
This project is for educational purposes only. Please check the website's terms of service before scraping.

<h1>👨‍💻 Author</h1>
Vaibhavi

⭐ Feel free to star ⭐ this repository if you find it useful!

