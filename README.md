# M Murugeswari - Portfolio

A 3D developer portfolio built with HTML, CSS, JavaScript and Three.js (r128). No build step.

## Run in VS Code
1. Extract the ZIP, then use File > Open Folder on `portfolio`.
2. Install the recommended "Live Server" extension, right-click `index.html`, choose "Open with Live Server".

Alternatives: double-click `index.html`, or with Node.js run `npm start` (downloads a small server on first run).

All runtime dependencies (Three.js and fonts) are included, so no `npm install` is needed.

## Structure
- `index.html` - page content (about, journey, profiles, contact)
- `css/styles.css` - design, animations, responsive layout
- `js/main.js` - skills, projects, demo links, 3D scene, interactions
- `assets/images` - portrait and screenshots
- `assets/fonts`, `assets/vendor` - fonts and Three.js, with licences

## Editing
- Photo: replace `assets/images/profile.jpg`.
- Projects and demo links: the `P` array in `js/main.js`. Skills: the `SK` array.
- Screenshots and GitHub links: the "Edit portfolio" button saves them only in your browser. To publish them for visitors, put them in the code. After the line that starts `let st=` in `js/main.js`, add for example:

      st.s0 ??= 'assets/images/attendance.png';
      st.g0 ??= 'https://github.com/muruges939-sys/YOUR-REPO';

  Numbers: 0 Attendance, 1 TeamConnect, 2 Breast Cancer, 3 Nine Step Game.

## Push to GitHub
Create an empty repository on GitHub, then in the VS Code terminal:

    git init
    git add .
    git commit -m "Add portfolio"
    git branch -M main
    git remote add origin https://github.com/muruges939-sys/YOUR-REPO.git
    git push -u origin main

## Host free with GitHub Pages
Repository Settings > Pages > Deploy from a branch > `main` / root > Save.
