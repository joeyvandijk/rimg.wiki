Some important remarks / questions answered about what this library tries to solve and what I (not) chose to support.

* Why the choice to use DOMContentLoaded?
** Only then I could traverse the DOM or use a reference to check if I need to adjust that image-reference.
* How can I change the width of an image?
** You can use the `style`-attribute, but I advise to use pure CSS (classes) to adjust dimensions in specific situations. 