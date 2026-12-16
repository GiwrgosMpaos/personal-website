# 👋 Personal Portfolio Website

My developer portfolio, built from scratch with HTML and CSS. It introduces
who I am, the technologies I work with, and the projects I've built, with
links to each project's code and live demo.

**🔗 Live site:** [giwrgosmpaos.dgmastudios.com](https://giwrgosmpaos.dgmastudios.com)

## 📸 Screenshots

| Home | About |
|------|-------|
| ![Home section with introduction](docs/screenshots/personal/home.png) | ![About me section](docs/screenshots/personal/about.png) |

| Skills | Projects |
|--------|----------|
| ![Skills section with my tech stack](docs/screenshots/personal/skills.png) | ![Projects section with project cards](docs/screenshots/personal/projects.png) |

## ⚙️ Features

- **Home:** a short introduction and quick links
- **About:** my background and what I'm working toward
- **Skills:** the technologies I use, from frontend to backend
- **Projects:** cards for my main projects, each linking to its GitHub repo
  and, where one exists, its live demo
- **Contact:** ways to reach me
- **Responsive layout:** works from desktop down to mobile

## 🛠️ Tech Stack

- **Structure:** Semantic HTML5
- **Styling:** CSS3 (Flexbox, Grid, Custom Properties, Media Queries)
- **Hosting:** Vercel, on a custom subdomain of [dgmastudios.com](https://dgmastudios.com)

## 🚀 Run it locally

No build step needed:

```bash
git clone https://github.com/GiwrgosMpaos/personal-website.git
cd personal-website
```

Then open `index.html` in your browser.

## 💡 What I Learned

- **Structure before style.** Planning the sections in semantic HTML first
  made the CSS simpler and the page easier to navigate.
- **Deploying to a custom domain.** Connecting a Vercel deployment to a
  subdomain of my own domain, and configuring `vercel.json` so the site root
  is served correctly.
- **Presenting projects honestly.** Not every project has a live demo, so
  each card only shows the links that actually work.
