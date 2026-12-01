# MemeCraft — Browser Meme Generator

![Meme Generator](docs/banner.png)

A lightweight **Python Flask** web application for creating custom memes in your browser. Choose a template, write top and bottom captions, adjust vertical positioning and text color, and preview the result instantly.

---

## Features

- **Built-in meme templates:** Ready-to-use images served from `static/img/`.
- **Custom captions:** Independent top text (`textTop`) and bottom text (`textBottom`) fields.
- **Position & color controls:** Adjust vertical Y-offsets (`textTop_y`, `textBottom_y`) and caption color (`color-selector`).
- **Simple Flask architecture:** Single-file backend (`main.py`) with Jinja2 templating (`templates/index.html`) and custom CSS (`static/css/style.css`).

---

## Getting started

### Requirements

- Python 3.8+
- Flask

### Run locally

```sh
git clone https://github.com/Alivavi0054/MemeCraft.git
cd MemeCraft
pip install flask
python main.py
```

Open `http://127.0.0.1:5000` in your browser to start making memes.

---

## License

This project is licensed under the [MIT License](LICENSE).
