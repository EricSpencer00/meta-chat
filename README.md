# meta-chat

meta-chat is a one-page log of dated messages. Each message is a `<p>` with a `<time>` in front of it, and the page renders them in order.

- **Plain HTML.** One file, `index.html`, with no build step and no script.
- **Dark and light.** The page follows the system colour scheme.
- **Add a message.** Copy an existing `<p>` and change the date and text.

## Run it

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## License

No license file yet.
