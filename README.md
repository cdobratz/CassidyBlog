# Personal Portfolio & Blog

A Flask portfolio and blog. Posts are Markdown files in `content/posts`, and the home page includes a Three.js scene from `meadow`.

`app.py` is the server. `templates/` and `static/` hold the pages and assets. `meadow/` is a React and Three.js project that Vite builds into `static/meadow`.

```bash
pip install -r requirements.txt && python app.py
```

Open http://localhost:8000.
