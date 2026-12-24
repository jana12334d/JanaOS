# JanaOS

**Jana Mufti · Interactive portfolio**

JanaOS presents my projects, experience and gallery through a desktop-inspired interface. After a short boot sequence, each section loads from a separate JavaScript module. The project list builds its filters from the categories in the data.

[My GitHub profile](https://github.com/jana12334d) &nbsp; / &nbsp; [Explore my interactive portfolio](https://jana12334d.github.io/jana123345d.github.io/)

## Featured work

[**Before the Third Bell · قبل الرنّة الثالثة**](https://github.com/jana12334d/jana123345d.github.io/tree/main/projects/before-the-third-bell) is an Arabic survival horror game in development. Its three protagonists inherit the consequences of each other's choices.

[Watch the in-engine preview](https://jana12334d.github.io/jana123345d.github.io/projects/before-the-third-bell/) &nbsp; / &nbsp; [Explore my data pipeline](https://github.com/jana12334d/heart-pipeline)

## Run JanaOS locally

From the repository root, run `python3 -m http.server 8000` and open [localhost](http://localhost:8000/). An HTTP server lets the browser load ES modules and local JSON. The page also loads styles from a CDN.

For the Vite workflow, install the dependencies with `npm install` and start `npm run dev`. The development server uses port 3000.

| File | Responsibility |
| --- | --- |
| [index.html](index.html) | Page structure and navigation |
| [assets/js/main.js](assets/js/main.js) | Boot sequence and module loading |
| [assets/js/modules/projects.js](assets/js/modules/projects.js) | Rendering and filtering the project list |
| [data/portfolio-data.json](data/portfolio-data.json) | Portfolio content |
| [assets/css/style.css](assets/css/style.css) | Shared interface styles |

<details>
<summary>Original development workspace</summary>

[Open the original AI Studio project](https://ai.studio/apps/ee0c3d28-a2d5-4d27-a8e7-b20e7d92a2e5). If working with Gemini features, keep the key in a local, untracked `.env.local` file using the `GEMINI_API_KEY` variable.

</details>
