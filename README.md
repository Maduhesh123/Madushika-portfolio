# Portfolio (Static)echo "# portfolio" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/Maduhesh123/portfolio.git
git push -u origin main

Files:
- index.html
- styles.css
- script.js

Open locally:
- Double-click `index.html` in your file explorer and open in a browser.

Serve with a simple static server (recommended for local fetches/features):
```bash
# Python 3
python -m http.server 8000
# then open http://localhost:8000