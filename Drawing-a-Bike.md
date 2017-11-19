# Drawing a Bike

When working from geometry parameters, start by ignoring the wheels completely.

This diagram shows the key parts of a (road) bike frame.

![Bike Frame Terms](https://www.geometrygeeks.bike/images/Geometry-Explainer-Tubes-v1.png)

The geometry table for the bike will describe some of these measurements.

> Different manufacturers will provide different measurements.

> Not all measurements will be available for every bike.

![Key Bicycle Geometry Measurements](https://www.geometrygeeks.bike/images/Geometry-Explainer-Image-v1-800px.png)

Which can be used to draw key points on the frame:

![Bicycle Geometry Measurements, with key points for wireframe](http://geometrygeeks.bike/images/Geometry-Explainer-Image-v2.png)

> For a fuller explanation of all these points, see: [Points on a Bike](https://github.com/geometrygeeks/visual-comparison/wiki/Points-on-a-Bike)

### Step 1A - Calculate the key points required to draw the bike

1. Bottom bracket (A) - The drawing's origin point.
    * For discussion ***X*** positive rightwards, ***Y*** positive {skywards|earthwards}?
    * ? Most geometry photos have the bike going forwards left-to-right
    * ? Positive UP for beginner accessibility, but positive DOWN will be required for visualisation?
1. Stack/Reach point on head tube (K), if S&R available.
1. Seat Tube top point (R), Top Tube/Seat Stays point (P)
1. Head Tube bottom point (H)
1. Down tube top point (I)
1. Rear wheel center (B)
1. Front wheel center (C)

### Step 2 - Draw the bike

Use the calculated key points from 1A with a web visualisation library to actually draw the frame.

### Step 1B - Share calculated sizes

Calculate the bounding box that contains the whole bike. Share the total height and width of the box, and share the location of the bottom bracket within the box. This will allow multiple bikes to be lined up side-by-side, both on the ground and with bottom brackets aligned.
