We want to have several notebooks:

Notebook1 - collectData
- Collect Open street map data and related images from mapillary
- collect images of streets with no surface tag
- filter streets with at least $numberOfimages(e.g. 5) corresponding images
- store images in format /.../wayid/imagekey

Notebook2 - trainNN
- Train neural network on downloaded images
- calculate KPIs for network
- store trained network

Notebook3 - scoring notebook
- read network
- predict batches (one complete wayId) of images
- wayId, imageId, predictionProbility in dictionary format (k:surfacetype,v: probability)
- store prediction

Notebook4 - update OSM
- filter on ways with good enough prediction quality / probability
- update selected wayID in the open street map
- clarify broader usage.
  -  https://wiki.openstreetmap.org/wiki/Automated_Edits_code_of_conduct
