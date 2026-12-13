# AM Auto Repair Mobile — website

Single-page site (`index.html`). Open it in a browser. No build step.

## Design
The homepage uses the "Livery" direction: it is painted like the work van (van white, tire black, one orange stripe,
dark bands for the quote bar and offers), with Sofia Sans Extra Condensed for headings and Sofia Sans for text.
The three hero mockups it was chosen from are in `directions/`.
To go back to the previous look, restore `index.html` from commit `e5dc332`.

## Photos (`images/`)
AI-generated with the AM logo:
- `hero-under-hood.jpg`: homepage hero. Mechanic under the hood in a customer's driveway, van parked on the street
- `driveway-battery.jpg`: battery install on a blue SUV in a driveway, van on the street
- `driveway-wide.jpg`: wide driveway shot with a silver SUV (used in the direction mockups)
- `mechanic-battery-office.jpg`: battery install in an office parking lot
- `brake-job.jpg`: brake pad replacement in a driveway, for the $60 promo

## Quote requests
Every "Get a Quote" and "Book Appointment" button opens a 4-step form: vehicle → service → contact → send.
The last step builds a text message with all the details and opens the customer's texting app,
addressed to (301) 806-6217. There's also a "Copy request" button for desktop visitors, plus a call button.
To change the number, edit `SHOP_PHONE` at the top of the `<script>` in `index.html`.

## Reviews
Add real reviews to the `REVIEWS` list at the top of the `<script>`, for example:
`{ text: "Great service!", name: "Jessica R.", place: "Gaithersburg, MD", stars: 5 }`.
While the list is empty, the page shows a "reviews coming soon" card.
