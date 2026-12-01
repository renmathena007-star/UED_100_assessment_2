# Coles Online Prototype (UED100 Assessments 2 and 3)

This is a front-end prototype of an online Coles grocery shopping website developed for UED100 Assessment 3. No frameworks.There are no accounts, no database and no real payments.

**Live site:** https://renmathena007-star.github.io/UED_100_assessment_2/

Features 
- Product search 
- Grocery categories (DEli, Dairy and Bakery)
- Products cards with images and prices
- Shopping cart and price total 
- Checkout demonstration 
- Contact form 
- Responsive layout 
- Confirmation messages 

Technologies Used 
- HTML 
- CSS
- JavaScript


## How to run
- Online: open the live site link above.
- On your computer: unzip the folder and double-click `index.html`, or open the folder in VS Code and click Go Live (Live Server). Keep `index.html`, `styles.css`, `script.js` and the `images` folder together, otherwise the page loses its styling and pictures.

Limitations
This a demonstration prototype. It does not process real payments, store real customer accounts or connect to a live grocery database.

## Files
- `index.html`: all the content (header, navbar, product cards, cart, contact form, footer)
- `styles.css`: the look and the responsive rules
- `script.js`: cart, search, menu button, form checks
- `images/`: compressed product photos
- `Evidence/`: screenshots from testing (Assessment 3)
- `REFERENCES.md`: APA 7 references for the citations in the comments
- `TESTING.md`: test table and validation tools
-  screenshots/ - Testing evidence 

## How it was built
The page layout (header, navigation bar, two columns, footer, media queries) follows the structure taught in the W3Schools tutorial "How TO - Make a Website" (W3Schools, n.d.-k), adapted into a grocery shop. The code was produced with AI help (see the AI acknowledgement below).

## Why no framework (technical specification)
I used plain HTML, CSS and JavaScript because this is a small single-page prototype. Plain code is quicker to build, easier to explain line by line, and loads fast without extra libraries. It also shows the core skills in this subject: semantic HTML, responsive CSS, and JavaScript for the cart and form checks. A framework such as Bootstrap would add files and code I did not need. PageSpeed Insights gave Performance scores of 100 (mobile) and 97 (desktop).

## Assessment 1 feedback and how I responded
- **Feedback:** the recommendations were brief and not fully developed. **Response:** I built them into the prototype as working features: simpler categories (Deli, Dairy, Bakery), a green confirmation message when an item is added, semantic HTML (header, nav, main, aside, footer) and smaller images for faster loading.
- **Feedback:** the technical points were generic. **Response:** I tied each point to something in the code, such as `textContent` for safe input, live regions for messages and the Menu button with `aria-expanded`.
- **Feedback:** the AI statement was missing. **Response:** the AI acknowledgement is below.

## Assessment 2 feedback and what changed in Assessment 3
- **No testing evidence:** I completed `TESTING.md` and ran a usability test with three participants (all tasks completed, SUS score 95.8). Screenshots are in the `Evidence` folder.
- **Repository did not match the submitted folder:** I uploaded the current files and the `images` folder and published the site on GitHub Pages.
- **Performance:** I compressed the product photos, and desktop Performance rose from 88 to 96.
- **README had placeholder text:** this README is now finished.

## Version history
The full history is on GitHub under Commits. Main stages: first version of the prototype, README revision, then the Assessment 3 uploads (images folder, compressed images and updated files).

## AI acknowledgement
I used Claude (Anthropic) as a study and writing support tool: for step-by-step help with testing and publishing, calculating SUS scores, drafting and editing report text, and suggesting fixes when my code did not work, I also used W3 schools for coding resources too. I ran the tests, collected the data and took the screenshots myself, and I am responsible for this submission. My full Statement of Acknowledgement is submitted with the assessment.