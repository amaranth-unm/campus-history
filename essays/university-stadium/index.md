---
# Change these five lines as soon as you copy this starter.
title: University Stadium
author: Estevan Torres
category: Athletics                  # change to a category from the student guide
header-image: university-stadium-sign.jpg   # the filename of your own image
header-caption: Collection ZIM CSWR UNM Archives UNMA 028 Box 14  Number acc 028 014 004

# Fill these in later, once your research is under way.
card-description: Replace this with two sentences that summarize the story your essay tells and why it matters.
start:                                   # the year your story begins, shown on the map

# Leave this line as it is.
layout: essay
--- 

Nestled nearly a mile high at an elevation of 5,100 feet in Albuquerque, New Mexico, University Stadium has served as the proud home of the University of New Mexico (UNM) Lobos football team for over six decades. 
Origins and Construction (1958–1960)
Prior to 1960, the Lobos played their home games at Zimmerman Field on the main campus. By the late 1950s, the growing university needed a modern athletic facility. Groundbreaking for the new venue took place in 1958 on UNM’s south campus. Designed by the architectural firm W.C. Kruger and Associates, the stadium utilized a unique "berm" style. Rather than relying on an expensive elevated steel superstructure, builders poured steel-reinforced concrete directly onto the earth carved into the local arroyo landscape. The initial construction cost approximately $4 million and yielded an opening capacity of 30,000 spectators. 
The stadium officially opened on September 17, 1960, with the Lobos decisively defeating the University of Mexico 77–6 (some historical accounts alternatively reference an early game against arch-rival New Mexico State). 
Expansion and Evolution
Over the years, University Stadium underwent multiple phases of expansion and modernization to accommodate growing crowds and elevate the fan experience:
•	1976: Prompted by strong local support and athletic leadership under Lavon McDonald, a new press box featuring private suites was constructed on the west side.
•	The 1990s & 2001: Construction added the L.F. "Tow" Diehm Facility, housing locker rooms, training areas, and athletic offices. Major renovations ahead of the 2001 season pushed capacity past 37,000 and integrated state-of-the-art video boards. Capacity peaked near 40,000 in the late 2000s before settling at its current official capacity of 39,224. 
•	2012: After 52 seasons of natural grass, the university replaced the playing surface with high-grade synthetic FieldTurf, later named Turner & Margaret Branch Field. 
Notable Events and Attendance Records
While the stadium's primary purpose is hosting UNM Lobo football, it has played host to several milestone sporting events and historic gatherings:
•	Record Attendance: The highest-ever crowd at University Stadium was recorded on September 17, 2005, when 44,760 fans packed the stands to watch the Lobos face instream rival New Mexico State.
•	Postseason Play: The venue hosted the NCAA Division II Football Championship game—then called the Zia Bowl—in December 1979 and December 1980. Since December 2006, it has been the permanent home of the annual New Mexico Bowl. 
•	Soccer Matches: The stadium has occasionally transitioned into a soccer pitch, hosting notable international fixtures, including a U.S. women's national team World Cup qualifier against Mexico in May 2004 and a U.S. men's national team friendly against Honduras in March 2005. 
•	Concerts: Beyond sports, University Stadium has welcomed massive entertainment acts, highlighted by historic stadium tours from Santana (1974), Metallica (1994), and a memorable performance by The Rolling Stones during their Bridges to Babylon Tour on October 30, 1997, drawing a crowd of over 34,000. 
Corporate Naming Rights
From 2017 to 2020, the facility was temporarily renamed Dreamstyle Stadium as part of a corporate naming-rights agreement with a local remodeling company. Following a corporate dispute in September 2020, the venue reverted to its historic and current moniker, University Stadium. 
Sources
•	University of New Mexico Athletics (GoLobos.com): Official records, historical schedules, and facility data.
•	Wikipedia & American Football Fandom: Comprehensive architectural timelines, historical seating capacities, and attendance milestones.
•	Ballparks.com & Stadium Journey: Archival construction statistics, engineering notes (berm-style construction), and renovation histories.


This first paragraph should give readers a quick way into your topic. Start with a scene, a question, a surprising fact, or a problem your essay will explain. You do not need to summarize everything here. Help the reader understand why this campus place, person, organization, object, or event deserves attention.

Keep the above lead paragraph first. Do not put an image, a heading, or any other component above it.

## Main Story

Use this section to tell the most important part of the history. Keep paragraphs short enough for online reading. A good paragraph usually develops one idea, source, moment, or change over time.

Use specific evidence from the archive. Name dates, people, places, decisions, conflicts, renovations, controversies, or missing records when they matter. The goal is not just to list facts. The goal is to explain what those facts reveal about UNM and its history.

<!-- Full-width figure. This is the default for any landscape photo wider than about 700px.
     image-path is just the filename: upload your images into this essay's folder,
     next to index.md. -->

{% include images/figure.html
  class="img-center"
  width="100%"
  caption="Replace this caption. Say why the image matters, not just what it shows, then cite where you found it: [Center for Southwest Research](https://econtent.unm.edu/), collection and box number."
  image-path="sample-archive-photo.jpg"
%}

Every image needs a caption, including this one. A caption should explain what the reader should notice and where the image came from. Captions accept Markdown, so use `[source](https://example.com/)` to link to a digital collection whenever the image has an online home.

## What Changed

Use this section to explain change over time. What did your topic used to be? How did people use it, describe it, fund it, argue about it, rename it, neglect it, preserve it, or forget it?

This is a good place to connect your specific topic to a larger campus pattern: enrollment growth, architecture, student life, race, gender, labor, protest, public memory, administration, technology, or access.

<!-- Carousel: use when you have three or more images that belong together but do not
     each need their own paragraph. Images are split on commas, captions on the | character.
     Carousel captions are plain text: Markdown links will NOT work here, so write out
     the collection name and box number instead of linking. -->

{% assign images =
"sample-archive-photo.jpg,
sample-second-photo.jpg,
sample-primary-source.jpg" | split: ','
%}

{% assign headers =
"Replace with a short slide title,
Replace with a short slide title,
Replace with a short slide title" | split: ','
%}

{% assign captions =
"Replace this caption. Explain what this slide shows and why it matters. Center for Southwest Research, collection name, box number.|
Replace this caption. Every slide needs one. Center for Southwest Research, collection name, box number.|
Replace this caption. Plain text only in carousels, so spell out the source instead of linking. Center for Southwest Research, collection name, box number." | split: '|'
%}

{% include images/carousel.html
  images=images
  headers=headers
  captions=captions
%}

Delete the carousel if you do not have a set of images that works this way. Three related photographs, a series of floor plans, or a run of newspaper clippings are all good candidates. Two images that need to be compared directly are usually better as a pair than as a carousel.

## Evidence

Use this section to show readers a document, not just a photograph. Scanned letters, meeting minutes, ledgers, clippings, and blueprints all reward close looking, and they prove you spent time in the boxes.

<!-- Portrait documents are the exception to the full-width rule. A tall scan at 100%
     is over 1200px tall and swallows the screen, so center it and leave it near 55%.
     Keep it centered, not floated. -->

{% include images/figure.html
  class="img-center"
  width="55%"
  caption="Replace this caption. Tell readers what to notice in the document and why it changes how they should understand your topic. Cite the collection, box, and folder."
  image-path="sample-primary-source.jpg"
%}

Explain what the document says, what it does not say, and how it fits the story. A source you actually read and explain is worth more than three you only mention.

## Why This History Matters

End by returning to the present. How should readers see this campus place, person, organization, object, or event differently after reading your essay? Point to continued use, memory, loss, gaps in the archive, or campus change rather than announcing a conclusion.

{% capture bibliography %}
- Replace this with your first source. Include enough detail that someone else could find it: collection name, box, and folder for archival material.
- Replace this with your second source.
- Replace this with your third source.
{% endcapture %}

{% include typography/bibliography.html
  title="Bibliography"
  content=bibliography
%}
