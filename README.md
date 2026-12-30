# Anya Singh portfolio

## Run
Install Node.js 22, then: `npm install` and `npm run dev`.

## Edit
- Name, email, phone, LinkedIn: `src/data.js`
- Photo: replace `public/images/profile.jpg` (3:4 portrait)
- Resume: replace `public/Anya_Singh_Resume.pdf` (keep the name)
- New projects: `src/components/Projects.jsx`
- New certifications: `src/components/Certifications.jsx`
- Page title and description: `index.html`

## Upload to GitHub
Create an empty repository, then:

    git init
    git add .
    git commit -m "Add portfolio"
    git branch -M main
    git remote add origin https://github.com/USERNAME/anya-portfolio.git
    git push -u origin main

## GitHub Pages
Settings > Pages > Source: **GitHub Actions**. Then open Actions and re-run the Deploy workflow if the first run failed.
Live at https://USERNAME.github.io/anya-portfolio/

## Vercel
Add New > Project > import the repository. Framework: Vite. Deploy.

## Contact form
It opens the visitor's email app. For direct delivery, connect a service such as Formspree in `Contact.jsx`.
