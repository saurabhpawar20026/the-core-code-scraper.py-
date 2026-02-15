# the-core-code-scraper.py-
import requests
from bs4 import BeautifulSoup
import json
from datetime import datetime

def scrape_news(url):
    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36'
    }
    
    try:
        response = requests.get(url, headers=headers)
        response.raise_for_status() # Check if the request was successful
        
        soup = BeautifulSoup(response.text, 'html.parser')
        headlines = []

        # This looks for all <h2> tags—common for news headlines
        for item in soup.find_all('h2', limit=10):
            text = item.get_text().strip()
            if text:
                headlines.append(text)

        return headlines

    except Exception as e:
        return f"Error: {e}"

def save_to_json(data):
    filename = f"headlines_{datetime.now().strftime('%Y%m%d_%H%M%S')}.json"
    with open(filename, 'w') as f:
        json.dump({"headlines": data}, f, indent=4)
    print(f"Successfully saved to {filename}")

if __name__ == "__main__":
    # Example URL (replace with a news site of your choice)
    target_url = "https://news.ycombinator.com/" 
    print(f"Scraping headlines from {target_url}...")
    
    results = scrape_news(target_url)
    
    if isinstance(results, list):
        for i, h in enumerate(results, 1):
            print(f"{i}. {h}")
        save_to_json(results)
    else:
        print(results)
