---
# Change these five lines as soon as you copy this starter.
title: Castetter Hall
author: America Gandarilla-Quian
category: Academic Building                 # change to a category from the student 
header-image: castetter-hall-21.jpn  # the filename of your own image
header-caption: UNM Archives

# Fill these in later, once your research is under way.
card-description: The history of Castetter Hall mirrors both biological education and research at the University of New Mexico. Built in 1952, the building has gone through several additions. This building exemplifies the university’s commitment to advancing the sciences, while maintaining some of its architectural history, in the process of enhancing opportunities for students’ education.
start: 1952                                  # the year your story begins, shown on the map

# Leave this line as it is.
layout: essay
---
Maya: Hey, Jordan! Are you heading to bio lab in Castetter?

Jordan: Yeah. I always get lost in that building. It’s huge.

Maya: It really is. I read it’s about 150,000 square feet.

Jordan: No wonder. How old is it, anyway?

Maya: It’s from around 1951, so it’s over seventy years old. The biology department moved in that same year.

Jordan: Wow. Who was Castetter? I’ve always wondered.

Maya: Edward Castetter. He was a biology professor and the department chair. He studied how Native peoples in the Southwest used plants for food, like agave and yucca.

Jordan: So he was a plant guy.

Maya: Kind of. He studied plants and people together. Later he became dean of the graduate school, then academic vice president, until he retired in 1961. The biology complex was named in his honor.

Jordan: That’s a lot of jobs. But the inside doesn’t feel that old. Some of the labs look brand new.

Maya: That’s because it’s been added onto a lot. There was an addition in the 1960s, then the Potter Wing, and a remodel in the early 1970s.

Jordan: Where did you learn all this?

Maya: UNM’s archives and the biology department’s history pages. They even have old construction records.

Jordan: Construction records? Sounds thrilling.

Maya: Not really. But the museum part is cool. Until 2001, the Museum of Southwestern Biology kept all its collections here. Plants, insects, fish, everything.

Jordan: In this building? Where did they put it all?

Maya: A lot of it was in the basement. The fish collection was crammed into a pretty small space.

Jordan: Jars of fish in the basement. Kind of creepy.

Maya: Kind of cool, though. And the whole collection started with Castetter’s own specimen collecting, back in 1928.

Jordan: So one professor’s collection grew into a big museum?

Maya: Pretty much. They moved it to the CERIA building across the way because they needed more room and better storage.

Jordan: Makes sense. Is the basement normal now?

Maya: Yes. It had a two-year, seven-million-dollar renovation that finished around 2007, so it’s much friendlier for students.

Jordan: That explains the study area down there. I thought I just got lucky.

Maya: Ha. And you know the greenhouse on the south side? That’s part of an addition that earned LEED Gold.

Jordan: What’s LEED?

Maya: It’s a rating for green buildings, ones that save energy and water. It was UNM’s first LEED-certified project.

Jordan: Impressive. I’ll look at it differently next time I walk by.

Maya: There’s more. Around 2012, people worried the building needed repairs, so a bond was proposed to pay for renovating Castetter and Riebsomer Halls.

Jordan: So it’s old, but it’s still getting fixed up.

Maya: Right. That’s probably normal for a big science building.

Jordan: Well, I should go. Lab starts in five minutes.

Maya: Same here. Come on, I’ll walk you to the right door this time.

Jordan: Please. Last week I ended up in a stairwell.

Maya: Everyone does at least once.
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
