# Testing and validation evidence
1. Purpose 
Testing was performed to check the functionality, layout and accessibility of the Coles Online Prototype. The tests helped ensure that the website features worked corrcetly and that the website was easy to use.

2. Functional Testing 
The following tests were performed to check the main features of the website.

| # | Test | Expected result | Chrome | Firefox | Safari | Edge |

| 1 | Open index.html | Red header, dark navbar, 8 products with pictures, cart on the right | Pass|
| 2 | Click Add to cart | Green message; cart shows the item and total |Pass|
| 3| Use + and - in the cart | Quantity changes; at 0 the item disappears |Pass|
| 4| Type "milk" in the search box | Only milk shows |Pass|
| 5| Click the Fruit, Dairy, Bakery links | Page jumps to that part |Pass|
| 6| Make the window narrower than 700px | Columns stack; links hide |
|behind the Menu button; button opens and closes them |Pass|
| 7| Send the empty contact form | Three error messages with a warning symbol |Pass|
| 8| Send the form filled in correctly | Confirmation message; form clears |Pass|
| 9| Click Checkout with an empty cart | Red message says the cart is empty |Pass|
| 10 | Type `<b>hi</b>` in the search box | Treated as plain text; nothing runs (XSS check) |Pass|

3. Responsive Testing 
The website was tested at different screen sizes in phone, tablet and desktop webpage. Works for all three technologies.

- Desktop: The website displayed teh product columns, navigation bar and shopping cart correctly.
- Mobiles: When the width was below 700px, teh product columns stacked and the navigation links moved behind the Menu button. The menu button also opened and closed the navigation links.

4. HTML and CSS Validation 
The prototype was checked using the W3C HTML validator and W3C CSS Validator. These tools were used to check the code for errors and posibble issues.

5. Accessibility Testing 
The Coles Online protptype was tested using the WAVE accessibiliy evaluation tool. 

The results showed:
- Accessibility errors:0
- Contrast errors:0
- Alerts: 10
- AIM score: 9.8/10

WAVE identified 10 alerts, including 2 redundant alternative text alerts and 8 possible heading alerts.Thes alerts were reviewed as part of the accessibility evaluation. The result suggest that the prototype has a strong accessibiity foundation, although further manual testing is still required.

6. Limitations 
Testing was completed by the developer, and no formal user testing was conducted. The prototype does not include a live backend,payment system or database. The checkout feature is only a demonstration and does not process real payments.

Validators: W3C HTML (validator.w3.org), W3C CSS (jigsaw.w3.org/css-validator), WAVE (wave.webaim.org), Chrome Lighthouse.
