# Sai Parampara

Website for Sai Parampara, traditional heirloom rice from Karnataka. Plain HTML, CSS and JavaScript with no build step, so it can be hosted on GitHub Pages as is.

## Structure

- `index.html`: the single-page site (hero, story, farmer, varieties, nutrition, recipes, enquiry form, footer)
- `css/style.css`: all styles; the colour palette is in the `:root` variables at the top
- `js/main.js`: English, Kannada and Hindi translations, the language switcher, nutrition tabs and the enquiry form
- `images/`: put photos here (for example the farmer portrait, which is a placeholder for now)

To change text, edit it in `js/main.js` for every language, and in `index.html` for the English text shown before a language is picked.

## Preview locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Deploy with GitHub Pages

1. Push this folder to the `main` branch of a GitHub repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. The site will be live at `https://<your-username>.github.io/sai-parampara/` within a minute or two.

## Still to do

- The enquiry form only shows a thank-you message. GitHub Pages can't receive form submissions, so connect a form service (such as Formspree) or replace it with an email or WhatsApp link.
- Replace the farmer photo placeholder with a real photo.
- Check `hello@saiparampara.com` is a real, working address.
