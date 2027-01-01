# Devarshi & Jay wedding invitation

A one-page, mobile-first wedding invitation website, made to be opened from a WhatsApp link.

This is a **test version**. The names are real, but the dates, venues, hotel, FAQ answers and story are sample details to be replaced.

## What's on the page

1. A burgundy satin cover with a gold D&J seal. Guests tap it, or pull the pearl string, to open it, and soft shehnai music starts (there is also a Skip opening button).
2. A marble palace scene with the names and date in gold.
3. A welcome card in a gold frame, where guests rub gold to reveal the date.
4. A Save the date calendar with a heart drawn around the wedding day.
5. Three hanging photo frames for the couple's photos.
6. The venue, with a Google Maps button.
7. A full-screen scene for each celebration, with an opening hand fan, a map link and an Add to calendar link.
8. Hotel details and FAQ, a dress code, and the seven vows in Gujarati and English.
9. An RSVP card that slides out of an envelope and sends the guest's reply on WhatsApp.
10. A floating menu with Events, Venue, RSVP and a music button.

## Changing the details

All the details are in one block near the top of the script in `index.html`, marked `WEDDING DETAILS`:

- `weddingStart`, `city`, `rsvpBy` and the `events` list (name, date, time, venue, map link, photo).
- `photos`: add the couple's photos to `img/` and list them here, for example `"img/couple1.jpg"`.
- `rsvpWhatsApp`: the family's WhatsApp number with country code, digits only, for example `"919800000000"`. The RSVP button stays greyed out until this is set.
- `hotel`, `hotelLink`, `faq`, `dress`, `contact` and `families`.
- `vows`: the Gujarati lines should be checked by a native speaker.
- Set `sample: false` to remove the "Test version" label.

Any detail left as `null` shows a dotted placeholder on the page.

## Opening it

Open `index.html` in a browser. It needs an internet connection for the fonts (Google Fonts) and the animation libraries (GSAP and Lenis, loaded from public CDNs).

## Putting it online

Any static host works, because it is plain HTML, images and one MP3 file:

- **Vercel or Netlify:** import this repository, with no build step and the root folder as the output.
- **GitHub Pages:** Settings > Pages > deploy from the `main` branch, root folder. Pages on a private repository needs a paid GitHub plan; otherwise make the repository public first.

Once the real details are in, the page will contain family names, dates and a phone number, so share the link only with guests.

## Credits

- Illustrated cover, palace scene and welcome card frame: made for this invitation with ElevenLabs image generation.
- Music: instrumental shehnai, tabla and tanpura track made for this invitation with ElevenLabs Music.
- Photos from [Pexels](https://www.pexels.com/license/), free to use under the Pexels licence:
  - Haldi: https://www.pexels.com/photo/33786308/
  - Mehndi: https://www.pexels.com/photo/32029488/
  - Sangeet: https://www.pexels.com/photo/34079358/
  - Wedding fire: https://www.pexels.com/photo/36053876/
  - Reception and venue: https://www.pexels.com/photo/37975403/
  - Burgundy satin (recoloured): https://www.pexels.com/photo/15067776/
  - Ivory satin (recoloured): https://www.pexels.com/photo/7717488/
  - Gold texture (cropped from a palace door): https://www.pexels.com/photo/41473212/
- Fonts: Cinzel, Pinyon Script, Cormorant Garamond, Jost and Hind Vadodara from Google Fonts.
- Animation: GSAP and ScrollTrigger (GreenSock), smooth scrolling with Lenis.
