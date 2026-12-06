# ask-the-truck

## How it works
1. The page sends my question as a POST request to proxy-key.
2. The proxy-key attaches my secret key to the request and sends it to Gemini.
3. Gemini answers proxy-key, and proxy-key sends back the answer to my question without the secret attached.

## Where the key is
The key is a variable in the Render environment.
It is not stored in the page, browser, or this repository.
Searching the repo for "AIza" returns no result.

## Links
- Live site: https://rja87sd.github.io/ask-the-truck/
- proxy-key: https://proxy-key-a3lh.onrender.com/