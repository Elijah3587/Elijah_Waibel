# Simple Website Starter

This `website/` folder contains a minimal static site using only HTML and CSS. It's intended as a starting point for small demos, class projects, or to learn basic web layout.

Files
- `index.html` — main page
- `styles.css` — single stylesheet for layout and styling

How to preview
- Quick (open in browser): double-click `index.html` or open it from your browser via File → Open.
- Serve locally (recommended for correct routing of some features):

  PowerShell:

  ```powershell
  cd "C:\Users\Elijah Waibel\Downloads\python\VS Copilot\website"
  python -m http.server 8000
  # then open http://localhost:8000 in your browser
  ```

  Or with Node (if you have `http-server`):

  ```powershell
  npm install -g http-server
  http-server -c-1 .
  # open the printed URL in browser
  ```

Customization ideas
- Replace the hero image with your own artwork or an `<img>` tag.
- Add additional pages and a small navigation system.
- Connect the contact form to a server endpoint or a service like Formspree.

Accessibility notes
- Use semantic elements and labels for improved accessibility.
- Check contrast ratios and add more descriptive alt text for images when used.

If you want, I can:
- Add a second page (about.html) and wire up navigation.
- Add a small build script (npm) to run a local dev server with live reload.
- Convert this into a simple template with variables for title/brand.
