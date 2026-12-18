# Galactic Supply Depot

A interactive space-survival supply store inspired by "Project Hail Mary" and "The Martian". Players start with a **20,000,000,000 credit** budget and must pack mission gear (like spacecraft, supplies for deep-space survival, etc.)

**Live Website:** [Play Galactic Supply Depot](index.html)

---

##  Features
- **Mission Briefing Title Screen:** Introduces the mission before entering the supply depot.
- **20 Billion Credit Budget System:** Real-time wallet tracking with automatic comma formatting (`toLocaleString()`).
- **Buy & Sell Ownership Logic:** Tracks owned gear in a JavaScript array so players can only sell items they have actually purchased.
- **Separate Cargo Bay Manifest:** Dedicated inventory screen showing currently packed gear, plus a **Sell All** reset button. (Inventory shows each thing indivisually :(" 
- **Sci-Fi Terminal Styling:** dark-space theme with monospace typography and smooth button hover animations.

---

##  Built With
- **HTML5** – Multi-screen page structure (`#title-screen`, `#store-screen`, `#inventory-screen`)
- **CSS3** – Custom dark space palette, Flexbox layout, and `:hover` transitions
- **JavaScript (Vanilla)** – Budget math, array inventory management, and dynamic DOM updates

---

##  How to Run Locally
1. Clone or download this repository.
2. Open `index.html` in any modern web browser (Chrome, Firefox, Safari, Edge).

---

## AI usage
Since it was my first time doing something like this, I used AI to learn HDML5, CSS3, and Javascript. Even if i am not fluent I learned alot from this project.

*Built for Hack Club's Tickets YSWS. Unofficial fan parody project—not affiliated with NASA or Andy Weir.*
