# Yiqiao Mao's Homepage

Source of https://maoyiqiao.github.io (English) and https://maoyiqiao.github.io/zh/ (Chinese).

- English page: `_pages/about.md`; Chinese page: `_pages/about_zh.md`
- Sidebar profile and links: `author` block in `_config.yml`
- Top menu: `_data/navigation.yml`
- Page styles: `_includes/homepage-style.html`
- To show a framework figure for a paper, put the image in `images/publications/` and replace that card's `<div class="publication-tile">…</div>` with `<img src="{{ '/images/publications/NAME.jpg' | relative_url }}" alt="TITLE" loading="lazy">`.

Built with Jekyll on [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io) (MIT License).
