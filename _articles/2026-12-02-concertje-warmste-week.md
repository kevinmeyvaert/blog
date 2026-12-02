---
layout: article
title: "One hour from announcement to Google: De Warmste Week on concertje"
date: 2026-12-02
last_modified_at: 2026-12-02
categories: [web-development, concertje]
tags: [concertje, seo, structured-data, search-console, festivals]
image: /assets/images/articles/warmste-week/festival-page.jpg
excerpt: "VRT announced the De Warmste Week line-up on Instagram and in a page of plain text. I put it on concertje at 08:24, the first visitor from Google arrived an hour later, and by the end of the day concertje had almost ten times its usual Google traffic."
---

{% include warmste-week/assets.html %}

On Tuesday morning, VRT announced the line-up for De Warmste Week in Mechelen. Six evenings at De Nekker, 18 to 23 December, with Bart Peeters, Editors, Black Box Revelation, Charlotte Adigéry & Bolis Pupul, Dimitri Vegas and a lot more. It went out on Instagram and on [a page on its own site](https://www.vrt.be/nl/de-warmste-optredens): a few paragraphs of text, with the acts listed per evening as plain lines like "19:00: Judith".

I put it on concertje at 08:24. The first visitor from Google arrived at 09:23. By the end of the day, concertje had 2,464 clicks from Google, almost ten times a normal day.

This is one event, so I won't claim concertje always ends up at the top of Google. On 1 December it took one hour, and most of the reason is the way concertje stores events.

## A text from Ruben

[Ruben](https://www.linkedin.com/in/ruben-van-der-linden-a993407a/), who helps me with partnerships for concertje, sent me the Instagram post that morning, with one line under it: "Trouwens - deze dingen zijn altijd slecht te vinden dus mss ook slim om dat als 'festival' toe te voegen." These things are always hard to find, so maybe add it as a festival.

![An iMessage from Ruben. He shares De Warmste Week's Instagram post, a red VRT image that says "Vlam mee in Mechelen" above names like Aaron Blommaert, Alice M, Amber Broos, Bart Peeters, Belle Perez, Bizzey and Black Box Revelation. Under it he writes: "Trouwens - deze dingen zijn altijd slecht te vinden dus mss ook slim om dat als 'festival' toe te voegen".](/assets/images/articles/warmste-week/ruben-imessage.jpg)
*The text that started it.*

He was right. De Warmste Week isn't a festival. It's a week of charity concerts, spread over six evenings, and the line-up lives in an Instagram post and a block of text. Events like that fall between the cracks of sites that list concerts and festivals.

So I added it as a festival, with six days, every act, the venue and the timetable: [concertje.be/festival/de-warmste-week](https://concertje.be/festival/de-warmste-week).

![The De Warmste Week 2026 festival page on concertje.be: a photo of the four presenters next to the title, 18 to 23 December 2026 at De Nekker in Mechelen, free tickets, an "Ik ga" button to pick your days and a toggle for updates when names are added. Below is a short description of the week and the start of the line-up.](/assets/images/articles/warmste-week/festival-page.jpg)
*The De Warmste Week page on concertje.be.*

## What happened next

- 08:24: the festival page is live.
- 09:23: the first visitor from Google.
- 20:00 to 21:00: the busiest hour, with 386 clicks from Google, more than concertje gets on a normal full day.

{% include warmste-week/bars.html
  values="201,231,187,274,253,193,234,188,246,221,219,181,186,208,273,267,256,330,433,274,218,300,321,288,295,285,267,250,2464"
  axis="3 Nov,17 Nov,1 Dec"
  avg="253"
  avg_label="average 253"
  peak_label="2,464"
  alt="Clicks from Google per day for concertje.be, 3 November to 1 December 2026. Every day stays between about 180 and 430 clicks, then 1 December jumps to 2,464."
  caption="Clicks from Google per day, 3 November to 1 December. The dashed line is the 28-day average." %}

Almost all of it went to De Warmste Week. The 11 pages for the event, including the festival page, its timetable and the six days, got 2,231 clicks. The rest of the site got 236, which is a normal day. Eight in ten clicks came from a phone.

The top searches were all for the line-up:

| Search | Clicks | Click rate | Position |
| --- | ---: | ---: | ---: |
| de warmste week 2026 line up | 955 | 38% | 2.3 |
| warmste week 2026 line up | 305 | 47% | 2.2 |
| line up warmste week 2026 | 246 | 43% | 2.4 |

For the biggest search, concertje sat around second place all day, and almost four in ten people who saw it clicked. Across the whole site, the click rate was 6.8% that day. Normally it's 1.2 to 1.5%.

{% include warmste-week/bars.html
  values="26,43,144,184,176,94,97,144,176,234,349,386,164,122,87,28,6,3,1,0"
  axis="09:00,15:00,21:00,03:00"
  alt="Clicks from Google per hour on 1 December, Brussels time, from 09:00. Clicks rise to about 180 around noon, dip in the afternoon, and peak at 386 between 20:00 and 21:00."
  caption="Clicks from Google per hour, Brussels time, starting at 09:00." %}

Some of those visitors also made an account. concertje counted 2,560 visitors on Tuesday, against about 450 on a normal day, and 34 new accounts, against about 7. Most of them signed up from the "I'm going" button: about one in five people who saw that prompt made an account. Tagging a set signed up about one in 25.

![PostHog's visitors chart for concertje.be over the last eight days. Wednesday to Monday each have between 428 and 466 visitors. Tuesday has 2,560. Wednesday, still in progress, has 201.](/assets/images/articles/warmste-week/posthog-visitors.jpg)
*Visitors per day in PostHog. The last bar is Wednesday morning, still in progress.*

## Why it ranked so fast

On Tuesday I filled in a festival, the same way I'd fill in Rock Werchter. The rest came from the framework every event on concertje goes through:

1. Every event uses the same data model, with its days, venue, acts and tickets stored the same way. Adding De Warmste Week filled the festival page, the timetable (the blokkenschema), a page per day and every artist page at once.
2. Page titles are generated from the data, so they match what people search for. This one became "De Warmste Week 2026 line-up: USED, Amber Broos en meer · blokkenschema". Put that next to "de warmste week 2026 line up" and it's almost word for word what people typed. VRT's own page is called "De Warmste Optredens".
3. Every page describes itself to Google in a format it reads directly, called JSON-LD. The festival page says it's a festival, with a music event per day, every act as a music group, the venue, the ticket prices, a list of common questions and the breadcrumbs back to the festival overview.
4. The festival, the timetable, the six days, the venue and every artist point to each other. Someone looking for one evening or one act found that page too, and Google found all of them through the first one.
5. Because all of this comes for free, the page was live on the morning of the announcement, with every act, day and venue filled in. On a search that didn't exist the day before, being early and complete counts for a lot.

## A note on the numbers

The Google numbers come from Search Console, including its fresh data, which can still move a little. Search Console days run on Pacific time, so its "1 December" is 09:00 Tuesday to 09:00 Wednesday in Brussels. Visitors and sign-ups come from PostHog. The sign-up rates are approximate, because PostHog counts the prompts per device and the sign-ups per person.

## Looking back

concertje usually grows slowly. A few more clicks a week, a festival page that climbs from page two to page one over a month. Tuesday was different, and only because the work had already been done. Nobody had to write a page, think of a title or remember to add the venue. The framework did that, and all I had to do was type in a line-up.

The other half was Ruben's tip. I wouldn't have thought of listing De Warmste Week as a festival. The events that are hard to find are exactly the ones worth adding, and I can't be at every concert or follow every scene myself. That's why I need help from people who go to other shows than I do and tell me when something is missing.
