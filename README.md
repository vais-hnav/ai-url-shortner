# AI URL Shortener

Turn a long web address into a short link or a QR code. You can choose a custom name for the link, see how often people open it, and use optional AI summaries and tags to organize saved links.

## Try it locally

With Docker running, start the FastAPI app and its PostgreSQL database from the project folder.

```sh
docker compose up --build
```

Open [the app](http://127.0.0.1:8000), choose **Guest → Continue as Guest**, and shorten a URL. Follow the new link to check the redirect. With the default settings, the short link works only on your computer.

[Full guide to accounts, analytics, AI settings and deployment](ai-url-shortner.md)
