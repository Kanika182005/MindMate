# MindMate 💜
### A supportive mental-wellness website concept

MindMate is a multi-page front-end project designed around mental-wellness awareness and everyday self-care. It brings together a welcoming home page, a sample chat interface, journaling prompts, breathing and self-care ideas, a profile dashboard, and a contact page.

> **Project status:** This repository currently contains a static front-end prototype. The chat is a sample interface, mood-chart values are demo data, and there is no connected AI service, backend, account system, or persistent data storage yet.

---

## ✨ Pages and current features

| Page | What is included |
| --- | --- |
| **Home** (`index.html`) | Introduction to MindMate, navigation, wellness-themed imagery, and feature highlights |
| **Chat** (`chat.html`) | Conversation UI with example messages and a message input layout |
| **Resources** (`resources.html`) | Journaling prompt, breathing-exercise options, and self-care suggestions |
| **Profile** (`profile.html`) | Sample mood-history dashboard and a line chart built with Chart.js |
| **Contact** (`contact.html`) | Contact form layout and support email display |

### Current implementation notes

- The chat page currently displays example conversation content; its message input is not connected to an AI or chat backend.
- The profile chart uses hard-coded sample mood values, not personal or saved user records.
- The contact form currently validates fields in the browser, logs submitted values to the console, shows a confirmation alert, and resets. It does not send messages to a server.
- Journaling, breathing, profile-setting, and reminder controls are currently presentation/prototype elements.
- No authentication, database, or persistent user-data storage is implemented.

These notes describe the current code so contributors and visitors know what is functional today.

---

## 🖼️ Visual gallery

The repository currently includes the following wellness-themed image assets. These are the project images, not captures of the rendered web pages.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kanika182005/MindMate/main/assets/girls-holding-hands.jpg" width="31%" alt="Illustration of supportive friendship" />
  <img src="https://raw.githubusercontent.com/Kanika182005/MindMate/main/assets/flower-quote.jpg" width="31%" alt="Floral motivational quote artwork" />
  <img src="https://raw.githubusercontent.com/Kanika182005/MindMate/main/assets/adhd-lightbulb.jpg" width="31%" alt="Lightbulb-themed awareness artwork" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/Kanika182005/MindMate/main/assets/flower-quote2.jpg" width="31%" alt="Second floral quote artwork" />
  <img src="https://raw.githubusercontent.com/Kanika182005/MindMate/main/assets/quote-hand.jpg" width="31%" alt="Hand-themed quote artwork" />
  <img src="https://raw.githubusercontent.com/Kanika182005/MindMate/main/assets/quote-hand2.jpg" width="31%" alt="Additional hand-themed quote artwork" />
</p>

**Explore the page source:** [Home](index.html) · [Chat](chat.html) · [Resources](resources.html) · [Profile](profile.html) · [Contact](contact.html)

> Actual browser screenshots of each page can be added once the site is rendered in a browser or deployed. This gallery intentionally uses the image files already present in the repository rather than presenting mockups as real screenshots.

---

## 🧰 Tech stack

- **HTML5** — page structure and content
- **CSS3** — styling, layouts, and responsive rules
- **JavaScript** — small client-side interactions on the contact page
- **Chart.js** — mood-history chart on the profile page
- **Google Fonts** — Poppins font on the home page
- **Font Awesome** — icon stylesheet referenced by the contact page

This repository is currently built with plain HTML, CSS, and JavaScript; it does not currently use React.js.

---

## 📁 Project structure

```text
MindMate/
├── assets/
│   ├── adhd-lightbulb.jpg
│   ├── flower-quote.jpg
│   ├── flower-quote2.jpg
│   ├── girls-holding-hands.jpg
│   ├── quote-hand.jpg
│   └── quote-hand2.jpg
├── chat.html
├── contact.html
├── index.html
├── profile.html
├── resources.html
└── README.md
```

The repository also contains an `assets.zip` archive.

---

## ▶️ Run locally

No build step or package installation is required for the current static version.

1. Clone the repository:

   ```bash
   git clone https://github.com/Kanika182005/MindMate.git
   ```

2. Open the project folder:

   ```bash
   cd MindMate
   ```

3. Open `index.html` in your browser.

For a smoother development experience, you can open the folder in VS Code and use the Live Server extension.

---

## 🌱 Planned improvements

- Connect the chat interface to a properly configured conversational service.
- Make journaling and breathing tools interactive.
- Add secure authentication and backend storage before introducing real user accounts or personal mood histories.
- Replace demo chart values with user-authorized, persisted data.
- Connect the contact form to a real, secure form endpoint.
- Improve keyboard accessibility, form feedback, and mobile navigation.
- Capture and add real browser screenshots of each page.

---

## ⚠️ Well-being and privacy note

MindMate is a student project/prototype for wellness-oriented experiences. It is not a medical device, diagnostic tool, or substitute for professional mental-health care. Do not enter sensitive personal or medical information into this demo. The current version does not provide secure account storage or confidential AI conversations.

---

## 👥 Team

Created by **Team Reactor-Jango**.

---

<p align="center">
  Made with care 💜 · MindMate
</p>