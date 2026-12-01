# Testing and validation evidence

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

Validators: W3C HTML (validator.w3.org), W3C CSS (jigsaw.w3.org/css-validator), WAVE (wave.webaim.org), Chrome Lighthouse.
