# Dental Business Website

A modern, responsive 6-page dental business website with a clean design and professional layout.

## Pages

- **Homepage** - Hero section, services overview, team preview, FAQ, and blog posts
- **Services** - Detailed information about dental services offered
- **Doctors** - Profiles of our expert dental team
- **About** - Mission, values, and information about the practice
- **Blog** - Dental health articles and tips
- **Contact** - Contact form and appointment booking

## Features

- Modern, responsive design
- Teal/turquoise color scheme
- Interactive FAQ section
- Appointment booking forms
- Team profiles with social links
- Blog section
- Newsletter subscription

## Deployment to Vercel via GitHub

To deploy this website to Vercel using GitHub integration:

1. **Go to Vercel Dashboard**
   - Visit [vercel.com](https://vercel.com)
   - Sign in or create an account

2. **Import GitHub Repository**
   - Click "Add New..." → "Project"
   - Select "Import Git Repository"
   - Choose "GitHub" and authorize if needed
   - Select the repository: `ksaremo23/dental-website-template`

3. **Configure Project**
   - Vercel will automatically detect it's a static site
   - Framework Preset: "Other" (or leave as auto-detected)
   - Root Directory: `./` (default)
   - Build Command: Leave empty (static site)
   - Output Directory: Leave empty (root is the output)

4. **Deploy**
   - Click "Deploy"
   - Vercel will build and deploy your site
   - You'll get a URL like: `https://dental-website-template.vercel.app`

5. **Automatic Deployments**
   - Future pushes to the `main` branch will automatically trigger new deployments
   - Each deployment gets a unique preview URL

## Local Development

Simply open `index.html` in your browser or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (npx)
npx serve

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla)
- Font Awesome Icons

## License

This project is open source and available for use.

