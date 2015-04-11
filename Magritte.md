## Usage Notes
### Container Customization
- Container constructor tag with containerPragma (#magritteContainer by default)
- Container extensions tag with containerPragma, ':', receives container to that point

This makes me think that MAContainerMorph is not well-implemented... Magritte allows one to define one’s own builder by subclassing a Visitor and overriding some of the methods used to place the user interface elements.

### Miscellaneous
The first paper describes that an instance uses the class description unless meta-edited e.g. by the user and then gets its own copy Adaptive-Model

Accessors: "Being able to reify model access opens a lot of new possibilities, such as to provide a security layer, or to dispatch data access to other sources, e.g., external resources (internet, database, file system)." Web Dev p16

Conditions: nice description in WD p. 17

## Redesign
Relevant-sounding Design Patterns have been [OO-ed](http://smalltalkhub.com/#!/~SeanDeNigris/DesignPatterns). The next step is to formulate the problem.

Problem: We have `aContainerDescription`, which describes `anObject`, and contains `descriptions` for each of the object's fields. We want to be able to:
- display in Seaside
- display in Morphic
- be validated
?