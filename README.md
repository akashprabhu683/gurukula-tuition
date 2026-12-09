# Gurukula Tuitions

A responsive, single-page website for Gurukula Tuitions, a tuition institute in Tiruvallur, Tamil Nadu. The site presents the institute's academic programs, teaching approach, faculty, learning environment, and admission enquiry options.

## Features

- Responsive navigation with a mobile slide-out menu.
- Hero and institute introduction sections.
- Highlights for teaching approach, student attention, assessments, and parent updates.
- Coaching program details for Classes 1–12, including CBSE and State Board coverage.
- Subject expertise, faculty profiles, and image gallery.
- Gallery lightbox with keyboard dismissal.
- Admission enquiry form that prepares the submitted details and opens a WhatsApp conversation.
- Floating WhatsApp enquiry interaction.
- FAQ accordion and back-to-top control.
- Scroll-triggered reveal effects, active navigation tracking, and animated statistics.
- SEO metadata and Open Graph tags.

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts (Outfit and Plus Jakarta Sans)
- Font Awesome icons

## Project Structure

```text
gurukula-tuition/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Run Locally

This is a static website and does not require a package installation or build step.

1. Clone the repository:

   ```bash
   git clone https://github.com/akashprabhu683/gurukula-tuition.git
   cd gurukula-tuition
   ```

2. Start a local server. For example, with Python:

   ```bash
   python -m http.server 5500
   ```

3. Open [http://localhost:5500](http://localhost:5500) in your browser.

You can also open `index.html` directly, although using a local server is recommended.

## Customization Notes

- Update the institute details, programs, fees, faculty profiles, contact information, and images in `index.html` before using the site for another institution.
- Update the WhatsApp destination number in `script.js` wherever the current number is configured.
- The admission form does not submit to a backend. It validates the entered phone number and opens WhatsApp with the enquiry details.
- Review the SEO and social-sharing metadata in the document head, including the canonical business URL and Open Graph image, before deployment.
- The sample institute claims, statistics, pricing, and faculty details are website content and should be verified with the actual institution before publication.

## License

No license is currently specified for this repository.
