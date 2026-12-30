# OCTANET_JUNE

Three web and mobile development tasks completed for the OctaNet internship (June batch, 2023).

| # | Task | Stack | Folder |
|---|---|---|---|
| 1 | Landing page | HTML, Bootstrap (built with Mobirise) | `Task1-Landing Page/` |
| 2 | To-do list app | React Native, Expo | `Task2-To Do List/ReactNApp/` |
| 3 | Website clone (Netflix landing page) | HTML, CSS, JavaScript | `Task3-Clone any Website/Netflix-Clone-main/` |

## Task 1: Landing page

A single-page responsive landing page.

- `index.html`: the page markup, using Bootstrap, the Jost font and Mobirise theme components (parallax, smooth scroll, dropdown navbar).
- `Task1-Landing_Page.mp4`: a screen recording of the finished page.

Note: the page loads its CSS, JS and images from an `assets/` folder that is not committed here, so `index.html` opens unstyled on its own. Watch the recording to see the intended result, or add the `assets/` folder back next to `index.html`.

## Task 2: To-do list app

A small React Native app, written with Expo, that keeps a running list of items (book names in this version).

- Type a name in the input and tap **Add book** to append it to the list.
- State is handled with the `useState` hook; the list is rendered from an array held in component state.
- Layout uses Flexbox through `StyleSheet`.

Run it:

```bash
cd "Task2-To Do List/ReactNApp"
npm install
npm start          # then press a (Android), i (iOS) or w (web), or scan the QR code in Expo Go
```

Built against Expo SDK 48 and React Native 0.71. Items live in memory only, so the list resets when the app restarts, and there is no delete or mark-as-done action yet.

## Task 3: Website clone

A static clone of the Netflix landing page: hero section, feature rows, an FAQ accordion and footer, in plain HTML, CSS and a short JavaScript file for the accordion.

Run it by opening `index.html` in a browser.

Credit: this folder is based on the open-source [Netflix-Clone](https://github.com/Susmita-Dey/Netflix-Clone) project by Susmita Dey, released under the MIT License. The original `LICENSE` and `README.md` are kept inside the folder.

## Repository structure

```
.
├── Task1-Landing Page/
│   ├── index.html
│   └── Task1-Landing_Page.mp4
├── Task2-To Do List/
│   └── ReactNApp/
│       ├── App.js
│       ├── app.json
│       ├── babel.config.js
│       └── package.json
└── Task3-Clone any Website/
    └── Netflix-Clone-main/
        ├── index.html
        ├── src/
        │   ├── index.js
        │   └── styles.css
        ├── LICENSE
        └── README.md
```

## Tech stack

HTML, CSS, JavaScript, Bootstrap, React Native, Expo

## Author

[Diva Gupta](https://github.com/GuptaDiva)
