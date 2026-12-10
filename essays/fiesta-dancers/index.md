---
# Change these five lines as soon as you copy this starter.
title: Fiesta Dancers
author: Santiago Gallegos
category: Public Art                # change to a category from the student guide
header-image: fiesta-dancers.jpg   # the filename of your own image
header-caption: New Mexico Digital Archives

# Fill these in later, once your research is under way.
card-description: The origins of "Festejo", or Fiesta dance and song originate from a want for freedom, happiness, and a life free from persecusion. The works of Luis Jimenez capture the beauty and message in his sculptures "Fiesta Dancers".
start:  1940                                 # the year your story begins, shown on the map

# Leave this line as it is.
layout: essay
---

How can a piece of art remembered for its "ugliness" and "earthiness" hold such importance to not only a college, but a community so often misplaced and mistreated by the public? This is the question that surrounds the origins and formations of this article. Luis Jimenez showed through his work the importance for people like him to continue to create artwork that creates outcry, while also showcasing the continued prejudice that surrounds himself and his people. 

Keep the above lead paragraph first. Do not put an image, a heading, or any other component above it.

## The Story of Luis Jimenez

Luis Jimenez, born in 1940 in El Paso, Texas, was a famous Chicano artist who pushed boundaries and expressed his culture through his works of art. By the early 1970s, he was working as a solo artist in El Paso, until deciding to move to New Mexico in 1972. He continued his works, producing the Fiesta Jarabe, or more commonly known as the Fiesta Dancers in 1996, until tragically passing away in his studio in 2006. His works portray two individuals, a male and female, posed ready to dance as a tribute to the Southwest working-class people.

<!-- Full-width figure. This is the default for any landscape photo wider than about 700px.
     image-path is just the filename: upload your images into this essay's folder,
     next to index.md. -->

{% include images/figure.html
  class="img-center"
  width="100%"
  caption="This is an early sketch of what the Fiesta Dancers would soon come to be. She is one of a few that Jimenez made prior to the making of the Fiesta Dancers. Eduardo Fuss Photograph Collection (PICT 2011-001), Center for Southwest Research and Special Collections, University of New Mexico Libraries"
  image-path="female-fiesta-dancer.jpg"
%}

Every image needs a caption, including this one. A caption should explain what the reader should notice and where the image came from. Captions accept Markdown, so use `[source](https://example.com/)` to link to a digital collection whenever the image has an online home.

## Origins of the Fiesta Dancers and the Outcry Surrounding Them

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
