# Tutor enquiry page demos

Two demo pages for tutors in Singapore. Both tutors are fictional.

- `home-tutor/`: a home tutor page that switches between Maths, Science, English and Chinese (add `#science`, `#english` or `#chinese` to the link)
- `tuition-centre/`: a P3–P6 small-group centre, with a weekly timetable and free-trial booking

Each form builds a WhatsApp message in the parent's browser. Nothing is stored or sent by the page itself.

To turn the tuition-centre demo into a real centre's page, follow [CLIENT-KIT.md](CLIENT-KIT.md): everything about the centre is in two marked blocks at the top of `tuition-centre/index.html`. Client pages are not kept or published in this repo.

The home-tutor demo still keeps its details in the page itself: set `WA_NUMBER` in its script to the tutor's WhatsApp number (country code, no plus sign), then replace the sample text.

Fonts: Figtree, Caveat and Lexend, under the SIL Open Font License, from Fontsource.
