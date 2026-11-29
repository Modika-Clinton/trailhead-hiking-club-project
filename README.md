# trailhead-hiking-club-project

A clean, responsive landing page and informational website for the **Trailhead Hiking Club**, built strictly with semantic HTML5 and modern CSS3. Designed to showcase upcoming group hikes, trail difficulty guides, and club membership details without relying on JavaScript or external frameworks.

🔗 **[View Live Demo](https://github.com/Modika-Clinton/trailhead-hiking-club-project.git)**

![Project Preview]("media folder/preview.png")

---

## ✨ Features

* **Responsive Design:** Adapts seamlessly from mobile phones to desktop monitors using CSS Flexbox and Grid.
* **Upcoming Hikes Schedule:** Clean card layout displaying trail distances, elevation gains, and difficulty badges (Easy, Moderate, Hard).
* **Pure CSS Interactions:** Smooth hover effects, sticky navigation bar, and mobile-friendly navigation without a single line of JavaScript.
* **Accessible & Semantic:** Built using proper HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and high-contrast typography for outdoor readability.

---

## 🛠️ Built With

* **HTML5** – Semantic markup and page structure
* **CSS3** – Custom properties (variables), Flexbox, CSS Grid, and media queries
* **Google Fonts** – [Arial, Helvetica, sans-serif]

---

## 📂 Project Structure

```text
trailhead-hiking-club/
├── index.html          # Main landing page
├── css/
│   └── styles.css      # Main stylesheet
├── images/             # Trail photos, video, and preview screenshot
└── README.md           # Project documentation
```

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Navigate to the project folder:**
   ```bash
   cd trailhead-hiking-club
   ```
3. **Open the site:**
   Double-click `index.html` to open it directly in your web browser, or use an extension like **Live Server** in VS Code.

---

## 🎨 Design Decisions & Lessons Learned

* I focused on making the pages presentable, then responsive for mobile first, later other screen sizes. 
* Used CSS Grid (`auto-fit` and `minmax`) to make the trail cards automatically wrap on smaller screens without needing excessive media queries.
* Chose an earthy color palette (`#2C3E2D` forest green, `#D97736` trail-marker orange, and `#F4F1EA` warm off-white) to reflect an outdoor aesthetic.

---

## 🔮 Future Improvements

* [ ] Add a CSS-only lightbox gallery for past club hikes.
* [ ] Create a dedicated `trails.html` page with interactive trail maps.
* [ ] Add a functional membership sign-up form connected to a form backend (like Formspree).

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

* The section below details the HTML roadmap and the areas applied in the project.
________________________________________________________________________________________________________
|*Basic tags*: !DOCTYPE, html, body, head and meta   | Used in the build up phase of all 5 pages       |
|____________________________________________________|_________________________________________________|
|*Textual tags*: h1 to h5, title, p, hr and br, links| used in hero section, head of all 5 pages for   |
| mark, sub, sup b / strong, i and em                | links, hr line at footer, mark for quote, br for|
|                                                    | spacing in forms, sup & sub for blockquote at   |
|                                                    | guide.html                                      |
|____________________________________________________|_________________________________________________|
|*Grouping tags*: div and span                       | used in code, glossary, changelog, next hikes,  |
|                                                    | testimonials, membership cards, gallery.        |
|____________________________________________________|_________________________________________________|
|*Standard attributes*: id and class, data attributes| used in the trailhead, hero section, hike cards |
|                                                    | testimonial cards, guide, quote, glossary,      |
|                                                    | changelog membership cards, gallery and form    |
|____________________________________________________|_________________________________________________|
|*Table tags*                                        | used in compare trails.                         |
|____________________________________________________|_________________________________________________|
|*List and types*: ordered & unordered list and      | used in next hikes, trail guide, membership     |
| nested list                                        | cards                                           |
|____________________________________________________|_________________________________________________|
|*Forms*: Labels & inputs, file uploads & validation | used in join.html                               |
|____________________________________________________|_________________________________________________|
|*Highliting changes*: del, s, & ins                 | used in trail guides                            |
|____________________________________________________|_________________________________________________|
|*Quotation/Citation*: abbr, cite, dfn, address, q,  | used in falcon trail guide                      |
|____________________________________________________|_________________________________________________|
|*Layoute tags*: header, nav, main, section, aside,  | used in homepage that is index.html, all 5 pages|
| footer and article                                 |for nav, main, header, footer.                   |
|____________________________________________________|_________________________________________________|
|*Embeded media*: img, video                         | used in gallery.html                            |
|____________________________________________________|_________________________________________________|