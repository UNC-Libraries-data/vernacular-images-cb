---
title: About
layout: about
permalink: /about.html
# include CollectionBuilder info at bottom
credits: true
# featured-image value can be one objectid for a photo object in this collection, a relative path to an image in this project, or a full url to any image. If left blank, no featured image will appear at top of About page.
about-featured-image: demo_031
# set background-position for featured image, "center", "top", "bottom"
position: bottom
# major heading to display over featured image
heading: About the Collection
# paragraph text below heading in featured image
sub-heading: 
# additional padding added to the feature to increase size. Give value in em or px, e.g. "5em".
padding: 6em
# Edit the markdown on in this file to describe your collection
# Look in _includes/feature for options to easily add features to the page
---

<!--## About CollectionBuilder CSV

This demo collection features items from the University of Idaho Library's [Digital Collections](https://www.lib.uidaho.edu/digital/), and is build using [CollectionBuilder-CSV](https://github.com/CollectionBuilder/collectionbuilder-csv).

CollectionBuilder-CSV is a "Stand Alone" template for creating digital collection and exhibit websites using Jekyll, given:

- a CSV of collection metadata
- a folder of images, PDFs, audio, or video files

Driven by your collection metadata, the template generates engaging visualizations to browse and explore your objects.
The resulting static site can be hosted on any basic web server.

[CollectionBuilder](https://github.com/CollectionBuilder/) is an set of open source tools for creating digital collection and exhibit websites that are driven by metadata and powered by modern static web technology.
See [CB Docs](https://collectionbuilder.github.io/cb-docs/) for detailed information.

{% include feature/image.html objectid="demo_001" width="75" %} 

<!-- IMPORTANT!!! DELETE this comment and the include below when you are finished editing this page for your collection. The include below introduces about page features. They will show up on your collection's about page until you delete it. 
{% include cb/about_the_about.md %} -->

## About the Project

The 'On the Books: AI-assisted Collections' Project aimed to investigate broadly how artificial intelligence (AI) can support the creation and use of collections as data from archival materials.  

The Vernacular Images Case Study explores how AI-assisted description can improve access to African American-focused photographs from UNC’s Southern Historical Collection. Working with faculty, library staff, and stakeholders from the academic community, the project is developing approaches to item-level description that support discovery, accessibility, and respectful representation. 

For more information about the project: [AI Assisted Collections - On The Books](https://onthebooks.lib.unc.edu/ai-assisted-collections/)

## About the Process

Our work on the Vernacular Images portion of the On the Books Project began with selection of a sample set of images (~400) from 10 collections within the Southern Historical Collection (SHC), which houses a broad collection of primary sources from and about the U.S. South. The 10 collections chosen for this project consisted of materials depicting Black individuals and families located within the American South. The materials selected for the sample set include both studio portraits and casual snapshots featuring Black individuals as the primary subjects, with the intention of utilizing Artificial Intelligence in promoting access to the materials and collections, while also ensuring equitable and respectful description of materials featuring Black individuals.  

After establishing the sample set, we began work on developing a prompt suitable for the aforementioned task; during this process, we made sure to spend ample time researching other projects with similar goals and methods, as well as descriptive guidelines from various institutions to ensure the prompt would yield descriptions usable by researchers or other users and comparable to those of an archivist or historian. A focused effort to develop this prompt occurred in the winter of 2025-26, but this process was ongoing until the project's completion, with several revisions and reworks occurring over the course of the project. Changes made to the prompt(s) during this time were prompted by active testing and troubleshooting utilizing a software hosting several AI models that allowed us to use the prompt on the sample images and make revisions according to the results. In addition to this method, the team utilized Inspect AI to compare the AI-generated metadata to archival "Golden Standard" metadata developed by an archivist and historian specializing in African Americans in the South, using a portion of the broader sample set. From these tests and analysis, we decided to use Google's Gemini 3.8 Flash for our project's purposes. The final prompt is comprised of five primary components that correspond to the main metadata components we deemed essential for digital access to the materials; these components include the image Title, Description, Location, Date, and Categorization tags. 

Following the initial prompt development and testing, the team conducted focus groups with Information and Library Science master's students and library staff to gain insight into stakeholder opinions, take into account any concerns, and implement feedback from those in the profession. 


## Methodology

## Key Challenges 

Throughout the process, we identified key areas and issues that posed a challenge for our work developing a usable prompt to integrate into archival workflows, as well as concerns raised with unclear solutions.  

- There is a lack of a clear ‘standard’ in archival description, leading us to grapple with this question: what information is most useful to users while also being replicable by AI across collections and images? 

- We were unable to conduct a focus group with researchers as we had originally intended, which could have provided insight for many questions concerning the prompt and overall description guidelines. This posed a challenge for us, as we had no direct feedback from users of the collections.  

- Our scope is limited, as we are only testing select models with images from Black family collections. The collections we chose, however, are still diverse as they span time periods, image formats and styles, and primary themes. 

- The issues we encountered (i.e. misgendering, identifying lighter-skinned Black people as white, etc.) raise concerns for potential issues with AI description of Black individuals across collections, as well as other minority groups in SHC collections. 


## Surprises

We also encountered several surprises while working on the project, including those listed below:

### Identifying Mistakes 

There were several instances of AI catching mistakes within finding aids, supplying corrected information in its description. 

### Applying Finding Aid Information 

Over the course of the project, AI across models have improved at utilizing contextual information to make correct assumptions about who or what is in an image. For example, in the case of the Lewis family collection, it was able to properly date the image based on the people in the image given context from the finding aid.
