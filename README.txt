
GETGadged final site package
============================

Files:
- index.html        (main page)
- photo_*.jpg       (sample images included)

How to add more images:
1. Put your images into the same folder as index.html (recommended names: photo_6.jpg, photo_7.jpg, ...).
2. Open index.html and inside the <div id="thumbs"> add new <img src="your-image.jpg" data-src="your-image.jpg"> lines, or
   simply upload the new images and replace the existing thumbs block with updated <img> tags referencing them.
   (Static hosting cannot auto-scan server directories. To display new images, add <img> tags to the thumbs section.)

Deploying:
- Upload all files in this folder to Netlify (drag & drop) or to GitHub repo root and connect to Vercel.
- Form submissions are handled by Formspree (action in the forms). Make sure your Formspree form ID is correct.

Notes:
- Countdown timer resets to 24 hours on each page load.
- The "Передзвоніть мені" button opens a modal form that sends to Formspree.
- Price/length selector updates a hidden price field that will be submitted with the form.
