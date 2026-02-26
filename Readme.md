🏠 Lahore Real Estate Market Analyzer
An automated data pipeline for scraping, cleaning, and analyzing property trends across major sectors in Lahore (Johar Town, DHA, and Bahria Town). This project identifies "market deals" by comparing live listings against calculated area averages.

🚀 Key Features
Multi-Sector Scraping: Automatically crawls 15+ pages of listings from Zameen.com.

Data Sanitization: Implements logic to filter "fake" or outlier listings (e.g., unrealistic prices).

Automated Deal Finder: Tags properties as a "YES" deal if they are 20% below the neighborhood average.

Visual Analytics: Generates bar charts comparing the Price per Marla across different city sectors.

🛠️ Tech Stack
Language: Python 3.x

Libraries: \* BeautifulSoup4: For HTML parsing and DOM navigation.

Requests: For handling HTTP requests and headers.

Pandas: For data manipulation and CSV storage.

Matplotlib: For data visualization.

Re: For regex-based price and size extraction.

📂 Project Structure
├── scraper.py # Main scraping engine
├── analyzer.py # Data analysis & visualization script
├── lahore_market_final.csv # Raw scraped data
├── best_property_deals.csv # Curated list of high-value deals
└── README.md # Project documentation
