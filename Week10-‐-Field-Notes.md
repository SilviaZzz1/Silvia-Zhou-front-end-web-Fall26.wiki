## The Curiosity Archive

For this week's experiment, I created a small interactive website called **The Curiosity Archive**, using the Wikipedia API.

Instead of asking users to search for something specific, I wanted to create an experience based on unexpected discovery. Each time someone clicks the "Discover Something" button, the website requests information from Wikipedia and reveals a randomly selected article.

I used `fetch()`, `async/await`, and JavaScript DOM manipulation to turn external information into a simple interactive experience. I also designed loading, empty, and error states so the interface can respond when information is delayed or unavailable.

### Reflection

**What changes when a website depends on information I did not create?**

I realized that I can design how information is presented, but I cannot fully control what information will appear. The API provides the content, while my design determines how visitors encounter it. This makes the website feel less predictable and creates opportunities for unexpected discoveries.

I was also interested in how a simple interaction could transform an ordinary search result into something that feels like opening a mysterious archive.

### Source

[[Wikipedia API](https://www.mediawiki.org/wiki/API:Main_page)](https://www.mediawiki.org/wiki/API:Main_page)