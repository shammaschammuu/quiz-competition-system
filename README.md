# Quiz Arena

Frontend-only prototype (HTML, CSS, vanilla JavaScript, Chart.js, jsPDF). No backend; accounts and progress are kept in the browser's localStorage.

## Run
Open `index.html` in a browser, or use the VS Code Live Server extension. Internet is needed for the font, Chart.js and jsPDF CDN files.

## Login
Demo: `student` / `demo123`. You can also register; registered users log in with username or email. Passwords are stored as a salted hash in localStorage, which is demo-level protection and not real security.

## Structure
- `index.html`
- `assets/css/style.css`
- `assets/js/app.js`
