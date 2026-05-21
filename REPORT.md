# Assignment 3 - Website Report

**URL:** [add deployed URL]

**Word count:** approximately 1,100 words, excluding references and captions.

## Site Overview

The website is for the Nomash Electrical Engineering Fellows Society (NEFS), a fictional student-run society for electrical engineering students. The site acts as a public event hub where students can discover upcoming career events, workshops, and social activities, then move toward registering or contacting the committee. The homepage prioritises event discovery, while the About page gives the society a clearer identity through its mission, history, event types, and committee information.

## Target Audience

The primary audience is undergraduate engineering students aged around 18 to 24 who want practical experience, career guidance, and a stronger connection with peers outside regular classes. Many of these users will visit quickly between classes or on mobile, so the site needs clear navigation, scannable event cards, and obvious calls to action.

The secondary audience is graduate students, alumni, and industry guests who may be interested in panels, networking nights, or mentoring opportunities. For this group, the site needs to look credible and professional, because it represents the society to people outside the student cohort.

## 1. Visual Design Style

The most important visual design decision was to replace the template's generic typography with a clearer engineering-focused identity: Montserrat for headings and Inter for body copy. The original HTML5 UP Massively template already had a strong editorial layout, but its default system font stack made the adapted site feel closer to a template than a specific student society.

Montserrat was chosen because its geometric uppercase letterforms suit an engineering society and make event headings feel structured and confident. Inter was chosen for body text because it is highly legible on screens and remains readable in longer paragraphs, such as event descriptions and the About page. The design also uses a consistent Nomash blue accent (#006DAE) across links, buttons, active states, and the event filter. This creates a recognisable identity without disrupting the template's existing layout.

This decision supports the target audience because students can quickly recognise headings, categories, and actions while still reading descriptions comfortably. The visual tone is professional enough for industry-facing content, but not so formal that it feels unwelcoming to first-year students.

## 2. Information Architecture

The most important information architecture decision was to organise the website around three main navigation choices: Upcoming Events, About the Society, and Club Info. These labels match the three most likely user questions: what is happening, who runs the society, and how can I join or contact them.

On the homepage, event cards are the central content type. Each card uses a repeated structure: category label, title, image, short description, and RSVP button. This consistency reduces scanning effort because users learn the pattern after the first card. The added category filter bar (All Events, Career, Workshop, Social) creates a second browsing layer for students who already know what type of event they want.

The filter bar is placed directly above the event grid, so the relationship between the controls and the affected content is clear. The active filter button changes colour, giving immediate feedback about the current page state. This supports usability because a student looking only for workshops does not need to manually scan and reject all non-workshop cards.

## 3. Image Optimisation

The most important image optimisation decision was to use compressed JPEG images for the photographic event and background assets. The current seven JPEG files total approximately 1.24 MB, which is appropriate for a small static event website and much lighter than using large uncompressed or PNG photographic assets.

JPEG is suitable here because the images are continuous-tone photographs rather than icons or graphics with transparency. The site also preloads the main background image in the document head, improving perceived loading for the first viewport. The result is a visually rich page that does not rely only on text, while still respecting mobile users and slower networks.

This matters for the target audience because students often browse society websites on campus Wi-Fi or mobile data. Lower image weight helps the site load faster and reduces the chance that users leave before the event cards appear.

## 4. Web Content Accessibility

The most important accessibility decision was to ensure all images carry descriptive alternative text and that interactive elements use clear, readable labels throughout the site.

The homepage images now include descriptive alternative text rather than empty alt attributes. This is important because the images are not purely decorative: they help communicate the nature of each event. Buttons and links also use clear visible labels such as "Join Us", "Details & RSVP", and "Send Message", which makes the user journey easier to understand.

The colour system also supports accessibility. Main text sits on light content panels with strong contrast, while the dark hero area uses white text. The blue accent is used for states and actions, but the design does not rely on colour alone because buttons also have borders, labels, and active styling.

## 5. JavaScript Interactivity

The most important JavaScript decision was to add two focused enhancements: Isotope for event filtering and Fancybox for the image gallery. These libraries support real user tasks rather than adding animation only for decoration.

Isotope powers the event category filter. When users click Career, Workshop, or Social, the event grid rearranges to show only relevant cards. This makes the homepage more useful as the number of events grows, because filtering scales better than forcing users to read every card.

Fancybox supports progressive disclosure for event imagery. Users can scan thumbnails in the grid first, then open a larger image only if they want more detail. This keeps the homepage compact while still allowing richer visual inspection. Both enhancements are initialised with small inline scripts near the end of the page, after the core template scripts have loaded.

## Current Improvements Still Needed

The strongest next improvement is to replace placeholder links (`href="#"`) with real or clearly simulated event detail pages, RSVP links, and social links. This would make the site feel more complete and reduce dead-end navigation.

The second improvement is to make the contact form more realistic. At minimum, the email input should use `type="email"` and the key fields should be marked as required. If backend processing is not part of the assignment, the report can explain that the form is a static prototype.

The third improvement is to capture final screenshots for the report: typography before/after, event filter in default and filtered state, file-size evidence for image optimisation, accessibility/validation evidence, and the Fancybox lightbox view.

## References

- HTML5 UP. Massively template. https://html5up.net/massively
- Google Fonts. Inter. https://fonts.google.com/specimen/Inter
- Google Fonts. Montserrat. https://fonts.google.com/specimen/Montserrat
- Font Awesome. https://fontawesome.com
- FancyApps. Fancybox. https://fancyapps.com/fancybox/
- Metafizzy. Isotope. https://isotope.metafizzy.co
- jQuery Foundation. jQuery 3.6.0. https://jquery.com
- W3C. Web Content Accessibility Guidelines (WCAG) 2.1. https://www.w3.org/TR/WCAG21/
- WebAIM. Contrast Checker. https://webaim.org/resources/contrastchecker/
