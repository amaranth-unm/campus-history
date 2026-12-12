---
# Change these five lines as soon as you copy this starter.
title: The Pit
author: Kaileb Atencio
category: Athletics                  # change to a category from the student guide
header-image: unm-the-pit.jpg   # the filename of your own image
header-caption: Stadium Journey, The Pit.

# Fill these in later, once your research is under way.
card-description: The Pit was not always the arena we know today. It started with an idea for a new basketball arena at UNM. But why did the university need a new one, and how did it become The Pit?
start: 1957                                  # the year your story begins, shown on the map

# Leave this line as it is.
layout: essay
---

Before The Pit was built, UNM's basketball team played at Johnson Gym. But as the university looked toward the future, a new arena was planned. What made UNM decide to build The Pit, and how did it become the arena we know today?


## Before The Pit

Before The Pit became UNM's basketball arena, the team played at Johnson Gym. Johnson Gym was built in 1957 and cost $2.5 million. It was an important part of UNM basketball before the university planned a new arena.

As the university looked toward building something bigger, the idea for a new basketball arena began. This would eventually become University Arena, which then seated around 15,000 people, but we now know it as The Pit.

<!-- Full-width figure. This is the default for any landscape photo wider than about 700px.
     image-path is just the filename: upload your images into this essay's folder,
     next to index.md. -->

{% include images/figure.html
  class="img-center"
  width="100%"
  caption= This photograph shows the new University Arena, which is now known as The Pit. Source: Center for Southwest Research, Facility Planning, Accession #028, Athletics Arena - The Pit, Box 5.
  image-path="university-arena.jpg"
%}

## Planning The Pit

In the spring of 1965, UNM started looking into building a new basketball arena. Tom L. Popejoy wanted the university to have a bigger place for basketball games. The plans were different from a normal arena because the seats would be built below ground. This would help save money on building costs and heating and cooling. The new arena was planned mainly for basketball and would have bleacher seating for fans.

<!-- Carousel: use when you have three or more images that belong together but do not
     each need their own paragraph. Images are split on commas, captions on the | character.
     Carousel captions are plain text: Markdown links will NOT work here, so write out
     the collection name and box number instead of linking. -->

{% assign images =
"arena-floor-plan.jpg,
university-arena-blueprint.jpg,
construction-of-pit.jpg" | split: ','
%}

{% assign headers =
"Arena Floor Plan,
Architectural and Mechanical Blueprint,
Construction of The Pit" | split: ','
%}

{% assign captions =
"This floor plan shows how the University Arena was originally planned. Source: Center for Southwest Research, Facility Planning, Accession #028, Box 5.|
This blueprint shows the architectural and mechanical planning for University Arena. Source: Center for Southwest Research, Facility Planning, Accession #028, Box 5.|
This photograph shows the construction of University Arena. Source: Center for Southwest Research, Facility Planning, Accession #028, Box 5." | split: '|'
%}

{% include images/carousel.html
  images=images
  headers=headers
  captions=captions
%}

## Evidence

{% include images/figure.html
  class="img-center"
  width="55%"
  caption="This architectural and mechanical blueprint shows the planning and design of University Arena. Source: Center for Southwest Research, Facility Planning, Box 5."
  image-path="university-arena-blueprint.jpg"
%}

This blueprint shows some of the plans for building University Arena. It helps us see what the arena was supposed to look like and how it was designed. Before The Pit could be built, people had to plan how everything would fit together. The blueprint does not explain every reason why UNM wanted a new arena, but it gives us a better idea of the work that went into planning it.

## Why The History of The Pit Matters

The history of The Pit matters because it shows how UNM basketball and the university changed over time. In 1975, athletic director Lavon McDonald requested a $2.1 million renovation that would add an extra 2,300 seats because of the sold out crowds at the games. He also wanted the improvements to make The Pit a place that could host NCAA basketball championships, which could bring more attention and money to Albuquerque. Another important part of the archives was a petition to rename University Arena after former basketball coach Bob King, who coached at UNM from 1962 to 1972. The petition was about how he helped make UNM basketball more successful and brought a lot of attention to the university. Today, The Pit continues to be the home of the Lobos and is recognized nationally for its unique design and its atmosphere. The building's layout, underground court, and fans help create one of the best arenas in college basketball. Its history helps explain how The Pit became more than just a basketball arena and why it remains an important part of UNM and the Albuquerque community.

{% capture bibliography %}
- Center for Southwest Research, Facility Planning, Accession #028, Box 5, "Athletics – Arena – The Pit – Addition."
- Center for Southwest Research, Facility Planning, Accession #028, Box 5, "Athletics – Arena – The Pit – Architects and Consultants."
- Center for Southwest Research, Facility Planning, Accession #028, Box 6, "Athletics – Arena – Bob King Court."
{% endcapture %}

{% include typography/bibliography.html
  title="Bibliography"
  content=bibliography
%}
