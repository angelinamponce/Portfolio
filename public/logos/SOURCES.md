# Logo sources

Downloaded 2026-10-19 from each organization's own website. Files are byte-for-byte as served,
except ey.svg (see below). None were redrawn, traced or recoloured; the strip tints them with CSS.

| File | Source | Notes |
|---|---|---|
| cpc.png | https://communityp.com/wp-content/uploads/2025/08/cpc-logo-2015_color-scaled.png | 2048×1024 PNG, transparent (alpha 1/255 background). CPC's site offers no SVG; its header PNG (CPC_logo.png) has an opaque white background, so it was not used. |
| brightshore.svg | https://brightshore.com/Brightshore-logo.svg | Header logo of brightshore.com (gtispartners.com redirects there). New Brightshore Capital mark, not the GTIS logo. |
| hackmit.svg | https://hackmit.org/assets/logo.svg | Logo referenced by hackmit.org's site bundle. Not the MIT institutional logo. |
| colorstack.png | https://cdn.prod.website-files.com/61ae4846c32bb55b23085ccd/621150da29e6f9048c44a6dd_Logo.png | Header logo of colorstack.org, 422×64 PNG with a transparent background. No SVG offered. |
| ey.svg | Inline SVG in the footer of https://www.ey.com/en_us (`#footer-ey-logo-image-1`) | Copied verbatim; the only addition is `xmlns="http://www.w3.org/2000/svg"`, which a standalone SVG file needs. Includes EY's "Shape the future with confidence" tagline, as on ey.com. |
| barclays.svg | https://home.barclays/content/dam/home-barclays/images/generic/barclays-wordmark.svg | Barclays wordmark from home.barclays' header (the header pairs it with a separate eagle file). |
| mit.svg | https://upload.wikimedia.org/wikipedia/commons/b/b8/MIT_2023_red_logo.svg (Wikimedia Commons, "File:MIT 2023 red logo.svg", public domain) | identity.mit.edu did not respond. Matches the mark shown on MIT's brand site (brand.mit.edu/logos-marks). Valid SVG with a viewBox, transparent background. |

## Leadership & Involvement thumbnails

Downloaded 2026-10-23 from each organization's own website, byte-for-byte as served. Shown on a dark tile; only
finance-society.jpg is changed on screen (CSS invert + screen blend, so its navy lines draw light on the tile).
colorstack.png (above) is reused here, cropped by CSS to its stack icon.

| File | Source | Notes |
|---|---|---|
| seo.png | https://www.seo-usa.org/wp-content/uploads/2018/05/cropped-SEO-favicon-01-270x270.png | SEO's red "S" site icon, 270×270 PNG, transparent. SEO Career's own site icon (career.seo-usa.org) is the full "SEO Career" wordmark, unreadable at thumbnail size, so the parent organization's mark is used. |
| alpfa.png | https://www.alpfa.org/_next/image?url=%2F_next%2Fstatic%2Fmedia%2FALPFA-logo.d411f01f.png&w=256&q=75 | ALPFA's header logo at the 256 px width alpfa.org itself serves (the original file is 6704×6184, 260 KB). 256×236 PNG, transparent. |
| finance-society.jpg | https://static1.squarespace.com/static/57f414e0b8a79bc04e0a2729/t/57f4186f2e69cf4a99bb8f4e/1475614832178/Social+Media+Logo.jpg?format=500w | Binghamton University Finance Society's square mark (bar chart and clock tower) from bingfinance.org, 500×500 JPEG, navy on white. |
| shpe.png | https://shpe.org/wp-content/uploads/2022/06/cropped-site-icon-270x270.png | SHPE's site icon (the four-swoosh mark, without the wordmark), 270×270 PNG, transparent. |

## Logo strip additions

Downloaded 2026-10-23, byte-for-byte as served except wecode.png (see notes). The strip tints them with CSS like the
others. alpfa.png (above) is shared with the Leadership list.

| File | Source | Notes |
|---|---|---|
| seo-career.png | https://career.seo-usa.org/wp-content/uploads/2022/04/SEO-career-red-black-website-logo.png | "SEO Career" header wordmark of career.seo-usa.org, 257×40 PNG, transparent. |
| shpe-wordmark.png | https://shpe.org/wp-content/uploads/2022/06/shpe-logo.png | Header logo of shpe.org (mark, wordmark and "Leading Hispanics in STEM" tagline), 681×211 PNG, transparent. |
| wecode.png | https://cdn.evbuc.com/images/1160380883/78859621087/1/original.20251023-045816 | Harvard WECode's organizer image on its official Eventbrite page (eventbrite.com/o/harvard-wecode-7699224935); harvardwecode.com sits behind a Cloudflare check that blocks downloads. 225×225 indexed PNG on a flat dark-grey square. The only change is an added tRNS chunk that marks the 57 near-black palette entries (background and the letters' dark drop shadow) transparent, so the strip's silhouette tint doesn't fill the square; no pixels were altered. |

## Anthropic

Downloaded 2026-10-24 from Anthropic's official press kit, byte-for-byte as served.

| File | Source | Notes |
|---|---|---|
| anthropic.svg | https://www.anthropic.com/press-kit (redirects to https://www-cdn.anthropic.com/ae59ca4ca194dac9c9dc3bc78c5829468cb0e8af.zip), file `Anthropic media resources/Anthropic logos/Anthropic logos/1 Anthropic logo/SVG/Anthropic logo - Slate.svg` | The Anthropic wordmark, 590×68 SVG with a viewBox, one path filled #141413 and no background (transparent). The strip tints it with CSS like the others. |

## On-dark variants (logo strip)

Made 2026-11-30 from the files above so the strip can show logos in colour straight on its dark green band. Only the
brand's dark ink is changed, to the site's cream #EFEBE1; every other colour, shape and pixel is untouched. The
originals stay as they are (the Leadership list still uses some of them).

| File | Made from | Change |
|---|---|---|
| anthropic-on-dark.svg | anthropic.svg | Fill #141413 → #EFEBE1 |
| mit-on-dark.svg | mit.svg | Fill #750014 → #EFEBE1 |
| hackmit-on-dark.svg | hackmit.svg | Stroke #000 → #EFEBE1, and a root `fill="#EFEBE1"` for the paths that defaulted to black |
| brightshore-on-dark.svg | brightshore.svg | Grey #6F7086 fills → #EFEBE1; the #7E9CBF blue kept |
| seo-career-on-dark.png | seo-career.png | Black "Career" pixels → #EFEBE1 (alpha kept); red "SEO" kept |
| cpc-on-dark.png | cpc.png | Navy #003478 pixels → #EFEBE1 (alpha kept; near-invisible background pixels left as is); green kept |
| shpe-wordmark-on-dark.png | shpe-wordmark.png | Navy #14255A pixels → #EFEBE1 (alpha kept); orange and blue icon and orange tagline kept |

Pixels were reassigned by nearest colour (dark ink vs. the brand colours kept). These are stand-ins, not official
reversed logos; replace any of them with the brand's own dark-background file under the same name.

## Harvest Time Church (Impact strip)

Added 2026-12-28 from the logo file supplied by the site owner (harvesttimechurch-trim.png, original kept in
source-assets/impact-logos/).

| File | Made from | Change |
|---|---|---|
| harvest-time-church-on-light.png | harvesttimechurch-trim.png (359×286) | Resized to 400×318; no other change |
| harvest-time-church-on-dark.png | harvest-time-church-on-light.png | Navy #263748 ink → #EFEBE1 by nearest colour (alpha kept); both teals kept |
