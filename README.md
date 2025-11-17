# Web-Scraper-for-News-Headlines
import requests
from bs4 import BeautifulSoup
from datetime import datetime

def scrape_titles(url):
    """
    Scrape <h2> and <title> elements from a given URL.
    Returns a list of extracted titles.
    """

    try:
        response = requests.get(url, timeout=10)
        response.raise_for_status()     # Catch HTTP errors
    except requests.exceptions.Timeout:
        print("❌ Error: Request timed out.")
        return []
    except requests.exceptions.HTTPError as e:
        print(f"❌ HTTP Error: {e}")
        return []
    except requests.exceptions.RequestException as e:
        print(f"❌ Network Error: {e}")
        return []

    try:
        soup = BeautifulSoup(response.text, "html.parser")

        titles = []

        # Extract <h2> tags
        for tag in soup.find_all("h2"):
            text = tag.get_text(strip=True)
            if text:
                titles.append(text)

        # Extract <title> tag (page title)
        page_title = soup.title.string if soup.title else None
        if page_title:
            titles.insert(0, page_title.strip())

        return titles

    except Exception as e:
        print(f"❌ Parsing Error: {e}")
        return []


if _name_ == "_main_":
    url = "https://www.bbc.com/news"  # Example URL — change as needed

    print(f"🔍 Scraping titles from: {url}")

    titles = scrape_titles(url)

    if not titles:
        print("⚠ No titles extracted.")
    else:
        # Create timestamped txt file
        filename = f"news_titles_{datetime.now().strftime('%Y%m%d_%H%M%S')}.txt"

        try:
            with open(filename, "w", encoding="utf-8") as f:
                for i, t in enumerate(titles, start=1):
                    f.write(f"{i}. {t}\n")

            print(f"✅ {len(titles)} titles extracted.")
            print(f"📁 Saved in {filename}")

        except Exception as e:
            print(f"❌ File Writing Error: {e}")
