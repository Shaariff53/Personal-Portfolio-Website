# Portfolio Website

My personal portfolio site, built with plain HTML, CSS and JavaScript. It covers my background, skills, selected projects and services, with a contact form.

![Home section](docs/screenshot.png)

## Features

- Single responsive page with a dark theme
- CSS 3D cube in the hero section
- Scroll reveal animations using the Intersection Observer API
- Contact form handled by [Web3Forms](https://web3forms.com), so no backend is needed

## Run it

```bash
git clone https://github.com/Shaariff53/Personal-Portfolio-Website.git
cd Personal-Portfolio-Website
python3 -m http.server 8000
```

Open <http://localhost:8000>. Any static host can serve the repository root as is.

## Project structure

```text
├── index.html     # Page content and scroll animation script
├── styles.css     # All styles
└── assets/
    ├── images/
    └── documents/
```

## Contact form

The form posts to Web3Forms with a public access key in `index.html`. The key only identifies the destination inbox. If you reuse this template, replace it with your own.

## License

The code is available under the [MIT License](LICENSE). Personal photos, documents and project images are not licensed for reuse.
