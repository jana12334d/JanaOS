# JanaOS · Project explorer

A desktop-inspired portfolio for exploring machine learning projects and Arabic games. The project index reads one JSON file and builds a filter for each category.

![JavaScript](https://img.shields.io/badge/JavaScript-ES%20modules-154044) ![Data](https://img.shields.io/badge/Data-JSON-93612c)

[![Underwater pursuit from Who Is Breathing?](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/pursuit.jpg)](https://jana12334d.github.io/jana123345d.github.io/projects/who-is-breathing/)

*In-engine still from [Who Is Breathing?](https://github.com/jana12334d/who-is-breathing-showcase), one of the projects indexed here.*

[Explore my interactive portfolio](https://jana12334d.github.io/jana123345d.github.io/) · [GitHub profile](https://github.com/jana12334d)

## Run locally

Serve the repository root over HTTP so the browser can import modules and read JSON. The browser loads Tailwind and fonts from a CDN.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost](http://127.0.0.1:8000/). The static page needs no API key.

## Try the interface

| Action | Expected result |
| --- | --- |
| Select **Data** | The Spark comparison and machine learning notebooks appear. |
| Select **Games** | Two cards link to design notes and separate previews. |
| Use Tab and Enter on **All** | All five projects return and the selected button reports its pressed state. |
| Enable reduced motion and reload | The intro skips straight to the main content. |

<details>
<summary><b>Where the code lives</b></summary>

- [Page shell](index.html) and [startup](assets/js/main.js)
- [Project renderer](assets/js/modules/projects.js) and [shared styles](assets/css/style.css)
- [Portfolio records](data/portfolio-data.json) and [experience panel](assets/js/modules/resume.js)
- [Profile binding](assets/js/modules/profile.js)

Records are trusted local content. Each project needs a title, description, category, tags and GitHub URL. Set `showcase` to true when the link documents a private implementation. Add an optional `demo` URL for the preview button.

</details>
