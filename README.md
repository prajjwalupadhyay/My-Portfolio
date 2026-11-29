# 🚀 Personal Portfolio — Prajjwal Upadhyay

A modern, responsive personal developer portfolio website built with **HTML5**, **CSS3**, and **JavaScript (ES6+)** to showcase my skills, education, projects, and contact details.

---

## ✨ Key Features

- **Interactive Hero Section**: Animated particle canvas background powered by **Particles.js** and dynamic typing text effect using **Typed.js**.
- **Dynamic Skills & Abilities**: Driven by [`skills.json`](./skills.json), supporting both external SVG skill badges (`skillicons.dev`) and embedded `<StackIcon />` SVG components from `tech-stack-icons`.
- **Projects Showcase & Individual Project Detail Pages**:
  - Dynamically renders project cards from [`projects/projects.json`](./projects/projects.json) with 3D tilt hover effects (**VanillaTilt.js**).
  - Clicking **View** on a project opens a dedicated, glassmorphic **Project Description Page** ([`projects/details.html`](./projects/details.html)) featuring:
    - Project category badge, title, and detailed overview.
    - **GitHub-style Language Usage Meter** with animated multi-color progress segments and an interactive legend.
    - **Automated Image Slideshow** (4-second interval) with manual controls, slide indicators, and pause-on-hover.
    - Direct links to **Live Demo** and **Source Code**.
- **Education & Qualifications**: Clean visual cards highlighting academic background (MCA at Galgotias University, BCA at GLA University).
- **Direct Contact & Live Chat**: Integrated contact form powered by **EmailJS** along with **Tawk.to** live chat support.
- **Smooth Animations & UX**: Scroll-triggered reveal animations (**ScrollReveal.js**), custom tab visibility title/favicon updates, and mobile-responsive navigation.

---

## 🛠️ Tech Stack & Libraries

| Category | Technologies Used |
| :--- | :--- |
| **Core Frontend** | HTML5, CSS3, JavaScript (ES6+), jQuery |
| **Animations & UI Effects** | Particles.js, Typed.js, VanillaTilt.js, ScrollReveal.js, Isotope.js |
| **Icons & Typography** | Font Awesome 5, Tech Stack Icons (`tech-stack-icons`), SkillIcons, Google Fonts (`Poppins`, `Nunito`) |
| **Integrations** | EmailJS (Contact Form), Tawk.to (Live Chat) |

---

## 📂 Featured Projects

The portfolio dynamically loads project data from [`projects/projects.json`](./projects/projects.json):

1. **Sign Language Translator** — Real-time sign language recognition and translation system converting hand gestures into readable text and speech (`Python`, `JavaScript`, `HTML`, `CSS`).
2. **Laravel Online Shop** — E-commerce platform built with Laravel featuring product management, shopping cart, checkout, order tracking, and admin dashboard (`PHP`, `Blade`, `JavaScript`, `CSS`).
3. **Real Estate Web Application** — Modern property listing and real estate discovery web app with interactive map search and property management (`TypeScript`, `JavaScript`, `CSS`, `HTML`).
4. **Hello-Doc-1.0** — Healthcare and doctor appointment booking platform connecting patients with medical professionals online (`JavaScript`, `HTML`, `CSS`).

---

## 📁 Project Structure

```text
My-Portfolio/
├── index.html                  # Main single-page portfolio landing page
├── 404.html                    # Custom 404 error page
├── skills.json                 # Technical skills dataset (icons & names)
├── package.json                # Node dependencies (tech-stack-icons utilities)
├── assets/
│   ├── css/
│   │   ├── style.css           # Primary stylesheet for landing page
│   │   └── 404.css             # Stylesheet for 404 page
│   ├── images/                 # Profile, education, and project assets
│   └── js/
│       ├── script.js           # Core logic (skills/projects fetch, EmailJS, ScrollReveal, Tilt)
│       ├── tech-stack-icons.js # Extracted SVG icon registry
│       ├── app.js              # Particles.js configuration
│       └── particles.min.js    # Particles.js engine
├── projects/
│   ├── index.html              # All-projects catalog page
│   ├── details.html            # Individual project description page template
│   ├── details.css             # Styling for project description page, language meter & slideshow
│   ├── details.js              # Dynamic data loader, GitHub language bar & 4s slideshow logic
│   ├── projects.json           # Project metadata, descriptions, images & language stats
│   ├── script.js               # Catalog page rendering & Isotope filtering
│   └── style.css               # Catalog page styling
└── experience/
    ├── index.html              # Experience timeline page
    ├── script.js               # Experience page scripts
    └── style.css               # Timeline styles
```

---

## 🚀 Getting Started Locally

Since the portfolio fetches data dynamically from [`skills.json`](./skills.json) and [`projects/projects.json`](./projects/projects.json), serve it over a local HTTP server rather than opening `index.html` directly via `file://`:

### 1. Clone the Repository
```bash
git clone https://github.com/prajjwalupadhyay/My-Portfolio.git
cd My-Portfolio
```

### 2. Run a Local Server
Using **VS Code Live Server**:
- Right-click `index.html` and select **Open with Live Server**.

Or using **Node.js / npx**:
```bash
npx serve .
```

Or using **Python**:
```bash
python -m http.server 5500
```

Then open `http://localhost:5500` in your browser.

---

## 🔧 Customizing Projects & Skills

- **Adding/Editing Skills**: Update [`skills.json`](./skills.json) with `"name"` and `"icon"` (either an image URL or `<StackIcon name="..." />`).
- **Adding/Editing Projects**: Update [`projects/projects.json`](./projects/projects.json). Each project object supports:
  ```json
  {
    "id": "project-slug",
    "name": "Project Title",
    "desc": "Short summary shown on the project card.",
    "fullDesc": "Detailed description shown on the individual project page.",
    "image": "https://example.com/cover.png",
    "images": [
      "https://example.com/slide1.png",
      "https://example.com/slide2.png"
    ],
    "category": "mern",
    "languages": [
      { "name": "TypeScript", "percent": 70.0, "color": "#3178c6" },
      { "name": "CSS", "percent": 30.0, "color": "#563d7c" }
    ],
    "links": {
      "view": "https://live-demo-url.com",
      "code": "https://github.com/username/repo"
    }
  }
  ```

---

## 📬 Connect With Me

- **GitHub**: [@prajjwalupadhyay](https://github.com/prajjwalupadhyay)
- **LinkedIn**: [Prajjwal Upadhyay](https://www.linkedin.com/in/upadhyay-prajjwal)
- **X (Twitter)**: [@Boogeymannx](https://x.com/Boogeymannx)
- **Instagram**: [@prajjwal.1006](https://www.instagram.com/prajjwal.1006)
- **Email**: [prajjwalupadhyay499@gmail.com](mailto:prajjwalupadhyay499@gmail.com)
