* Installed ollama.
* Played around with different free models like gemma3, phi, qwen3.5:9b
* Set up my python environment and installed dependencies
* Used a python web scraper to fetch content of a website and fetched it to a llm
* Made the llm summarize the content in the way I want.
* There are two types of prompts:
- System prompt (Telling the llm what role it plays and how it should behave including any additional instruction it should follow)
- User prompt (Telling the specific request instruction .i.e Take the url of x website and summarize it)


For example,

A simple web scraper:
```
from bs4 import BeautifulSoup
import requests

headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/117.0.0.0 Safari/537.36"
}

def fetch_website_contents(url):
    """
    Return the title and contents of the website at the given url;
    truncate to 2,000 characters as a sensible limit
    """
    response = requests.get(url, headers=headers)
    soup = BeautifulSoup(response.content, "html.parser")
    title = soup.title.string if soup.title else "No title found"
    if soup.body:
        for irrelevant in soup.body(["script", "style", "img", "input"]):
            irrelevant.decompose()
        text = soup.body.get_text(separator="\n", strip=True)
    else:
        text = ""
    return (title + "\n\n" + text)[:2_000]
```

Calling the llm to summarize the content we got from scraper:
```
from openai import OpenAI
openai = OpenAI()
def summarize(url):
    website = fetch_website_contents(url)
    response = openai.chat.completions.create(
        model = "gpt-6-luna",
        reasoning_effort = "none",
        messages = messages_for(website)
    )
    return response.choices[0].message.content
```