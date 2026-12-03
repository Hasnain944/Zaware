# Zaware: Business Consultancy & Technology Group

The official website of Zaware, a technology and business consultancy group that works with clients across software development, education and training, e-commerce and AI automation, in the UK and Pakistan.

## Pages

| Page | File | What it shows |
|---|---|---|
| Home | `index.html` | 3D hero, services strip, ecosystem cards, services tabs, client cards, network diagram, insights, contact |
| About | `about.html` | Who we are, values, live network diagram, how we work |
| Services | `services.html` | Four divisions with their services |
| Our Clients | `clients.html` | ZevIQ AI, HCA London, Inspire Click, ShadBaad Virsa, Inclick |
| Partner With Us | `partner.html` | Who we partner with and why |
| Insights | `insights.html` | Article topics with category filter |
| Contact | `contact.html` | Contact form, details and FAQ |
| 404 | `404.html` | Page not found |

## Four divisions

1. **Software Development**: custom LMS, SaaS platforms, AI web apps, care management software
2. **Education & Training**: CPD-accredited healthcare courses, Care Certificate, mandatory and corporate training
3. **E-commerce & Retail**
4. **AI & Automation**: AI chatbots, n8n business automation, LLM and GPT integration, custom AI agents

## Features

- Interactive 3D hero built with Three.js (falls back to a CSS version if WebGL is not available)
- Live network diagram showing Zaware, its four divisions and its clients (click a client to open its website)
- Animated logo preloader, custom cursor, smart header, word-by-word headlines and a back-to-top button with a progress ring
- Particle background in the hero of every inner page
- Scroll animations, 3D tilt cards and animated counters
- Page transitions and a scroll progress bar
- Insights page with category filter
- Contact form with server-side sending (`contact.php`)
- Responsive layout for phone, tablet and desktop
- Respects "reduce motion" settings for accessibility

## Brand

- Name: **Zaware** (always with a lowercase "e")
- Logo: final. Do not change `assets/logo.svg` or the logo shapes.
- Colours come from the logo and must stay the same:
  - Navy `#102033`
  - Teal `#10B7A5`
  - Orange `#F26A3D`
- Colour rule on the network diagram: divisions (connected directly to Zaware) are teal, clients are orange.

## Folder structure

```
index.html  about.html  services.html  clients.html
partner.html  insights.html  contact.html  404.html
contact.php          Contact form handler (needs PHP hosting)
.htaccess            Server settings
robots.txt
assets/
  style.css          Shared styles for the inner pages
  fx.css  fx.js      Premium effects (preloader, cursor, header, headlines)
  site.js            Shared menu, reveal, tilt and form scripts
  net.js             Network diagram for the About page
  logo.svg  favicon.svg  favicon-512.png  apple-touch-icon.png  og-image.png
```

The home page keeps its own styles and scripts inside `index.html`.

## Running it locally

1. Extract the zip.
2. Open `index.html` in Chrome or Edge, or use the **Live Server** extension in VS Code.
3. Keep the internet on. The fonts and the Three.js library load online.

The contact form only works on a server with PHP (for example Hostinger).

## Going live (Hostinger)

1. Open **File Manager** and go to `public_html`.
2. Delete the default `index.php` or `default.php`.
3. Upload the zip and extract it so `index.html` sits directly in `public_html`.
4. Turn on SSL.
5. Send a test message through the contact form.

## Still to fill in

- **Email, phone and office address.** Search for `EDIT:` in `index.html` and `contact.html`. The email `info@zawaregroup.com` is a placeholder.
- **Contact form emails.** Set `TO_EMAIL` and `FROM_EMAIL` in `contact.php`.
- **Services of three clients.** ShadBaad Virsa, Inclick and Inspire Click still show earlier text and need to be confirmed with each client.
- **Insights articles.** The three cards are sample topics. Replace them with real posts.
- **Legal pages.** Privacy Policy, Terms and Cookie notice are not added yet.

## Notes

- Services for ZevIQ AI come from zeviqai.co.uk, and HCA London details come from hcalondon.co.uk.
- Do not use made-up numbers on the site. Only show figures the client confirms.
- External libraries: Three.js r128 (cdnjs) and Google Fonts (Urbanist).
