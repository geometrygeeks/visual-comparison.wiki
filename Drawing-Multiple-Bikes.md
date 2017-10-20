# Drawing Multiple Bikes Together

To draw multiple bikes we will need to:

- draw multiple individual bike objects (see also: [Drawing a Bike](https://github.com/geometrygeeks/visual-comparison/wiki/Drawing-a-Bike))
   - with opacity control
- each bike object should expose its width and height, and the position of the origin (bottom bracket) within the width *x* height bounding box
    - when comparing frame geometry it is useful to overlay bikes at the bottom bracket, however
    - people are generally used to looking at bikes sitting on the ground
    - The first should be the default, but it would be good to allow switching between the two
- the layer ordering of the bikes should be controllable
    - to allow "bring to front" type functions
- there should be a control panel, allowing the user to interact with the visualisation
    - show/hide individual bikes
    - "on ground" vs "on bike" geometry comparison.
