owners: @dylanedwardmoore

# Apricot Stone City Wikii
_Welcome to the Apricot Stone City Dev Platform!_
<br />
![apricot_stone_city_night_icon](https://user-images.githubusercontent.com/5395091/175830425-d815ed07-26ac-4d92-ba4c-cd32dbceecae.png)
<br />
## Table of contents
* Architect's "how to" guide
* Neighborhoods
> * [Carol Arrives at Apricot Stone City](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/n.Carol-Arrives-at-Apricot-Stone-City) [GAME START]
> * [Norman's Adventure](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/n.Norman's-Adventure)
> * [Norman learns about training data at "Three Broomsticks" at Apricot Stone City](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/n.Norman-learns-about-training-data-at-%22Three-Broomsticks%22-at-ASC)
> * [Unsupervised learning](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/n.unsupervised-learning)
> * [Norman Potter and the training data](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/n.Norman-Potter-and-the-training-data)
> * [Norman and the taxi driver intro to AI](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/cs.Norman-and-the-taxi-driver-Intro-to-AI)
> * [Norman Learns about Gradient Descent](https://github.com/empower-lab-dartmouth/apricot-stone-city/wiki/n.Norman-Learns-about-Gradient-Descent)
## TODOs
* [page name] what's changed, i.e. since commit
## Overview
The goal of this wiki is provide a community space for developing content for the interactive Apricot Nut City game.
## Terminology 
Throughout this wiki, you will see the following domain specific terms used. We introduce these here with their definitions.
### Architect
Someone who is involved in creating content on the wiki and/or developing the chatbot itself.
### Learning mission
A learning mission is a concept, often framed as a definition of a term or a series of milestones, that the architects have decided should be a learning objective for the platform.
### Guide
A character who repeatedly appears in the game and plays a particular role in moving the plot or learning missions along.
### Story ore
A story from the real world that is put onto the wiki by an architect. Story ore can include text, audio, video, etc.
### Townsperson
Someone who was interviewed by an architect to create story ore.
### Mining
The act of conducting field interviews with people in the (real world) community to generate story ore. 
### World design
High level decision making about gameplay and big picture objectives.
### Neighborhood planning
The act of associating one or more learning missions with story ore. This process involves community discussion around which stories are best able to teach what.
### Convo blueprinting/convo blueprint
Convo blueprinting means making choices about how best to accomplish the goals set out by a neighborhood design. These include style choices. The end deliverable of this process is called a "conversation blueprint" or "convo blueprint," for conciseness.
### Convo writing/convo script
Convo writing means converting a convo blueprint into finished content that can be used in a chatbot. This finished content is called a convo graph.
### Chatbot engineering
This means converting convo scripts into runnable chatbot code.
### Production/prod
Code that is running on a remote server and can be used by anyone in the real world at any time (unless the remote server crashes).
### Local
Code that is running on a personal computer and can be used by anyone in the real world only as long as the personal computer is running the server.
## Architect's "how to" guide
### Organization
All pages in the wiki should be named with the following structure, with words separated by dashes:
[page type abbreviation].[page subtype/subtype abbreviation, if applicable].[page name].[page name index, if applicable]
For instance:
lm.machine-learning.supervised-learning.definitions

other abbreviations:
* Story ore -> so
* world design -> wd
* convo blueprint -> cb
* neighborhood -> n

### Creating learning missions
Learning missions should be created with following header content structure: 
* mission content
* Linked neighborhood planning pages
* milestones (optional)
* assessment (optional)
* reason for inclusion (optional)
* reference links (optional)

### Creating story ore pages 
Story ore pages should be created with following header content structure: 
* Metadata
* Raw content links
* Field Interview Notes

### Creating neighborhood planning pages 
Neighborhood planning pages should be created with following header content structure: 
* Linked story ore pages
* Linked learning missions pages
* Neighborhood Plan with links to convo scripts

### Guide pages 
Guide pages should be created with following header content structure: 
* Guide function
* Related guides (links)
* Guide traits
* Guide character arc (with links to convos or neighborhoods)

### Creating convo script pages
Convo script pages should be created with following header content structure: 
* Linked neighborhood
* Linked learning mission
* Convo script (using hyperlinks to handle choices)