---
# Change these five lines as soon as you copy this starter.
title: Coronado Hall
author: Adam Velasquez
category: Dormitory
header-image: coronado-hall-archive.jpg
header-caption: UNM Digital Archive - Dormitory - Coronado Hall - looking east across dirt lot

# Fill these in later, once your research is under way.
card-description: Replace this with two sentences that summarize the story your essay tells and why it matters.
start:                                   # the year your story begins, shown on the map

# Leave this line as it is.
layout: essay
---

Coronado Hall is one of UNMs most diverse and social dormitories. It is also one of its oldest and most storied. The hall was first proposed in 1955, after a need for more more men's dorms with the major growth of the university, the project planned to house 300 students without food service. With the project being finished in 1959, Coronado Hall has become an instantly recognizable stable of UNM housing.



## Initial Doubts

The brand new dormitory was not met with unanimous praise. Many New Mexicans were hesitant on if the construction would be worth it in the long run. The project was estimated to cost 1,800,000 dollars. With the major growth of the university being the main factors for the construction people feared that the dormitory wouldn’t be enough. UNM had limited funds and with millions being spent on this dorm some thought that there still wouldn't be enough space.


<!-- Full-width figure. This is the default for any landscape photo wider than about 700px.
     image-path is just the filename: upload your images into this essay's folder,
     next to index.md. -->

{% include images/figure.html
  class="img-center"
  width="100%"
  caption="1957 Article from THE NEW MEXICAN [Center for Southwest Research](https://econtent.unm.edu/)"
  image-path="coronado-doubts-article.png"
%}



## Unanimous Decision

When naming the hall it was important to the building committee that the name would be derived from the history, culture and geography of the region. The Student Affairs Division suggested the name Coronado Dormitory. The Building Committee unanimously decided on the name December 18th of 1958 while it was being constructed.




<!-- Carousel: use when you have three or more images that belong together but do not
     each need their own paragraph. Images are split on commas, captions on the | character.
     Carousel captions are plain text: Markdown links will NOT work here, so write out
     the collection name and box number instead of linking. -->

{% assign images =
"CORO BLUE UD - Copy.jpg,
coro-black-ud - Copy.jpg,
coro-ud-picture.jpg" | split: ','
%}

{% assign headers =
"Vote Decided on and Reported,
Student Affiars Division Suggestion,
Students Sitting Outside Coronado" | split: ','
%}

{% assign captions =
"This letter was sent to President Popejoy reporting on the vote and the offical new name of the mens domritory. Center for Southwest Research.|
This leter to President Popejoy was confirming the new name while reminding him to let Professor Gafford know of the plans to build the dorm. Center for Southwest Research.|
This photo shows two students sitting outside the dormitory,enjoying the scenery Center for Southwest Research" | split: '|'
%}

{% include images/carousel.html
  images=images
  headers=headers
  captions=captions
%}



## Architecture

Coronado was originally designed and built by Shaefer, Merrill and Assoc. The lobby and bathrooms were later renovated by McClain + Yu. The renovations focused on updating the lobby and the bathrooms. McClain + Yu was focused on maintaining historical significance while also allowing students to have access to modern amenities. The bathrooms also were made gender neutral with floor to ceiling doors. This transformed this dorm into both a historical and modern living space for students.

<!-- Portrait documents are the exception to the full-width rule. A tall scan at 100%
     is over 1200px tall and swallows the screen, so center it and leave it near 55%.
     Keep it centered, not floated. -->

{% include images/figure.html
  class="img-center"
  width="55%"
  caption="This is a floor plan for the lobby and first floor of Coronado, Center for Southwest Research."
  image-path="coro-arch-side.jpg"
%}



## How its Changed

Coronado was always meant to be a dorm, however it was meant to be a men’s only dorm. This is very different from today as the dorm is extremely diverse and is advertised as being very social. The location has always looked the same but renovations have always been changing how the dorm is viewed. The dorm used to feature a mural titled “The Spirit of Man ” ; it was a 10 by 15 foot tall mural that explored the exploration of man's limitless knowledge. It was eventually removed but the artist Guillermo McDonald would hold lectures and the mural was a major talking point.

{% include images/figure.html
  class="img-center"
  width="100%"
  caption="1964 atricle discussing the mural loacted in Coronado being the location for a lecture, showing it had impact on the UNM community [Center for Southwest Research](https://econtent.unm.edu/)"
  image-path="coro-mural-real.jpg"
%}

## Coronado Continued 

This dormitory has been around for a long time. It is a marker for the expansion of the university and continues to be a recognizable landmark. Despite its historical prowess it still manages to evolve and be a stepping stone for growth all these years later at UNM.

{% include images/figure.html
  class="img-center"
  width="55%"
  caption="Overhead View of Coronado Hall [Center for Southwest Research](https://econtent.unm.edu/)"
  image-path="coro-final-fr.jpg"
%}

{% capture bibliography %}
- UNM Center for Southwest Research, Zimmermann Library 
- McCLAIN + YU Architecture and Design https://www.mcclain-yu.com/unm-coronado-hall-phase-iii
- McCLAIN + YU Architecture and Design Coronado Hall Renovation https://www.mcclain-yu.com/feed/2023/8/11/unm-coronado-hall-renovation
- UNM Housing https://housing.unm.edu/residence-halls/coronado-hall.html
{% endcapture %}

{% include typography/bibliography.html
  title="Bibliography"
  content=bibliography
%}
