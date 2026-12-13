# Angel Pola G. Orajay | Portfolio Website

A one-page, responsive personal portfolio made for IT110 Web Systems and Technologies at Caraga State University.

**Live site:** _add your Vercel link here after deploying_

## Sections

Home, About, Experience, Skills, Projects, Certificates and Contact.

## Features

- Fixed top navbar that highlights the section you are viewing and turns into a menu button on phones
- Smooth scrolling between sections
- Responsive layout from small phones to wide desktop screens
- Image viewer for the certificates and the crochet gallery (closes with the Esc key)
- Semantic HTML, alt text on images, and readable color contrast

## Built with

- [Nuxt](https://nuxt.com/) and [Vue 3](https://vuejs.org/)
- [Tailwind CSS](https://tailwindcss.com/) plus custom CSS in `app/assets/css/main.css`
- Google Fonts: Fraunces and DM Sans
- Deployed on [Vercel](https://vercel.com/)

## Run it locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Project structure

```
app/
├── assets/css/main.css      design tokens, fonts and custom styles
├── components/              one component per section, plus navbar, footer and image viewer
├── composables/             useActiveSection.ts (navbar section highlight)
├── layouts/default.vue      navbar, page content and footer
├── pages/index.vue          the single page that stacks all sections
└── app.vue
public/images/               photos, certificates, project screenshots and crochet pictures
```

## Projects featured

- **RM Dormitel:** hotel booking website (Figma prototype)
- **PreOrder Ani:** pre-ordering platform for farmers (front end)
- **Crochet Creations:** my handmade crochet pieces

## Author

Angel Pola G. Orajay, 3rd Year IT student at Caraga State University
Email: angelpola.orajay@carsu.edu.ph
