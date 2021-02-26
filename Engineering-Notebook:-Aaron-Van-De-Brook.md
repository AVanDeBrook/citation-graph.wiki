# Engineering Notebook: Aaron Van De Brook

### 2/22
* Finished the LaTeX parser (with the exception of the index terms). Grabs the abstract, citations, bibliographies, etc. from a LaTeX paper.
* Skipped flask and opted for just opening the generated doxygen html from a python script.

### 2/18
* Refining/creating code to grab important sections from the paper (have the abstract working so far, working on citations/contributions next).
* Started on manually generated graphs. Using example papers first to keep things simple and then expanding from there.
* Going to start messing with flask this weekend so we can have some semblance of a prototype for the demo.

### 2/16
* Finally created a system design (for the back-end at least). Still need to come up with ideas for the front end design.
  * Thinking of using Flask for ease of use between front and back ends
* Created/cleaned up some code to give us a starting point on the parser modules

### 2/10
* Figured out some details for the LaTeX parser, starting writing some code to find important sections (e.g. Abstract, Citations, etc.)
  * Need to convert to classes for modularity when using it in a 'back-end'
* Once the parsers are separated into classes, will starting working on creating the C-like functions for Doxygen to process, then front-end framework

### 2/2 - 2/4
* Got BibTeX parser 'working', wrote a few functions to grab paper information and convert them into C-like functions
* Uploaded some (or all) of the files that Liu emailed us

### 1/28
* Met with team in person to discuss initial design

### 1/27
* Attempted to meet, rescheduled for 1/28/2020

### 1/26
* Met with Liu to discuss ideas

### 1/25
* Met with team to write project ideas

### 1/21
* Team met with Liu, Liu proposed project idea