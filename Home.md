Welcome to the lair wiki!

I have no idea what I'm doing and it feels AMAZING! I have ideas though, bite-sized projects that we can both work on and code against. And all the ideas are around tabletop gaming or digital games that help recreate that feeling. Things like automatic grid maps, dice rollers, 5e random character generator, general gaming tools.

Before anything else though, we need dice. 

## Dice Dice Baby

A front-end for requesting die rolls in common tabletop formats (i.e. 3d6) that uses a backend REST-based service for parsing, logging, and sharing each request. At its simplest it's a text box hooked up to a basic string parser that splits on the letter `d` and returns a final value. From there we can handle more complex inputs (3d6+4s4+10-2), show individual die values instead of a lump sum, create shared rolling rooms for groups so everyone can be part of the roll, allow group commenting on various rolls in the shared room, saving roll sessions into various formats, etc.

Depending on spare time I'm thinking two week sprints but I could go to one week.

### Sprint 1

- (shawn) learn how to create a REST api, hosted somewhere, using something cool, that takes a string like "3d6" and returns the result of that die roll
- (yosh) create a UI allowing someone to enter their die roll request "3d6", submit, hit the REST end-point, display the results

### Sprint 1 Retro

- We show each other what we did and how we did it

### Sprint 2

- We swap, I figure out how to create a UI front-end that calls a REST service and spits the results back.
- For testing we have the other piece we coded in sprint 1 and that we've verified works

### Sprint 2 Retro

- How was it?

### Sprint 3

- Anything goes
- Possible backlog items
  - shared dice rooms, used for online groups that might not trust their mates
    - ui to show everyone's rolls (user name, dice request, dice result, timestamp)
    - ui theming
  - update server to return individual roll results
    - "3d6" comes back as [3,5,2] instead of 10
    - allows client apps to show individual die values
  - update ui to support individual die values
    - picturing a Messenger IM thread
  - add die roll commenting to shared rolling rooms
    - die roller can set a title
    - anyone can add comments, acts like a sub-thread, like "this roll has 6 reactions"