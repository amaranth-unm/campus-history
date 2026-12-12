---
# Change these five lines as soon as you copy this starter.
title: Clark Hall
author: Emory Harrison
category: Academic Building                 # change to a category from the student guide
header-image: Clark-hall-building.jpg  # the filename of your own image
header-caption: UNM Digital Collections

# Fill these in later, once your research is under way.
card-description: The development of Clark Hall as a building undergoing construction for academic measures. Students who will pursuit sceintifc studies will be impacted heavily by the result of the building, and what it has to offer for those who need the kind of space it provided in order to accomdodate those studies. 
start:                                   # 1907

# Leave this line as it is.
layout: essay
---

The Clark Hall building has been around for 75 years, creating a space for students who are interested in partaking in academic fields such as chemistry, engineering, or other science courses. It has been created to be a space of student collaboration and academic studies. 


Keep the above lead paragraph first. Do not put an image, a heading, or any other component above it.

## Background

In 1951, UNM had finally opened up the new chemistry building that awaited students after consistently being taught in Hodgin Hall. This new building would then be called Clark Hall, after paying homage to the chemistry professor during this time John D. Clark. After continuous complaints about the campus which held chemistry teachings, this new hall would open up a spacious building with four rooms on each floor, laboratories, and storage room for chemical equipment, allowing students to be more involved with their education through a new chemistry hall established at UNM.  

![Historic Drawing of Clark Hall](Clark-hall-sketch.jpeg) 

{% include images/figure.html
  class="img-center"
  width="100%"
  caption="Sketch of the exterior design of the Clark Hall building: [Center for Southwest Research]"
  image-path="sample-archive-photo.jpg"
%}

Every image needs a caption, including this one. A caption should explain what the reader should notice and where the image came from. Captions accept Markdown, so use `[source](https://example.com/)` to link to a digital collection whenever the image has an online home.

## John Dustin Clark 

John D. Clark, born in 1882, held a major impact towards the incoming students of UNM post WWI as their assistant professor in the chemistry department. He was someone who devoted much of their time and energy to the subject of chemistry itself, while also maintaining regular interests such as football during his free time. He came to UNM in 1907 who focused on his teachings surrounding geology at the time, ultimately becoming a highly respected faculty member during his time here. His impact came from his devotion in shaping the development of UNM through the nature of its scientific education offered to students. 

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

## Construction and Contributers

An expansion of the building was planned during the later years in the 60’s. J. L. Riebisomer was a professor who specialized in chemistry and is who the right wing of the building is named after. Plans for the overall building were established in 1951, with Edward Holien and John Gaw Meem dedication to the architectural design of the building itself. They both were put to complete plans in the process of this academic building being constructed and the design they were to withhold. They also went through the process of being involved with a construction contractor referred to as K.L. House Construction Company. They had gone down a more modern approach when designing the structural aspects of this building. However, the planning and construction couldn’t have been done without UNM president David S. Hill, who contributed to the access of several academic buildings through financial improvements, faculty development, and an expansion of some of the academic programs. He held a large impact in the success of the Clark Hall building as he was an important figure behind development for this structure. 

<!-- Portrait documents are the exception to the full-width rule. A tall scan at 100%
     is over 1200px tall and swallows the screen, so center it and leave it near 55%.
     Keep it centered, not floated. -->

{% include images/figure.html
  class="img-center"
  width="55%"
  ![Document of Clark Hall](Clark-hall-document.jpeg)
  caption="Clark Hall document that discusses that proposes the addition of a new chemistry building:[Center for Southwest Research]" 
  image-path="sample-primary-source.jpg"
%}

Explain what the document says, what it does not say, and how it fits the story. A source you actually read and explain is worth more than three you only mention.

## Interior and Exterior Design: 

The design of the building was taken to have a more modern approach as recommended by Meem, Holien, and Hill. The building on the outside was to increase in size, while having large glass windows in order to provide natural lighting to the inside of the building. Stucco and concrete constructions were incorporated to the design of the exterior, while also having a decorative main entrance into the building. For the interior, they wanted excessive, spacious classrooms for lecture halls and chemistry equipment being used by students. There was a need in the accommodation for its scientific major as it specialized in that type of field for education. They wanted to provide that natural lighting essence through incorporating bigger windows that were higher up, so distractions were limited towards what was going on in and outside of the classrooms. Several floors were added, with a North, East, South, and West elevation mapped out of the building to plan out where each lecture hall and science room would be added. The immediate education needs were essential in providing a future expansion towards the element of student’s academic success in their scientific fields and studies. 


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
