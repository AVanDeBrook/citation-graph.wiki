# Engineering Notebook: Aaron Van De Brook

### 3/11
* Refactor endpoint function to use [`@after_this_request`](https://flask.palletsprojects.com/en/1.1.x/api/#flask.after_this_request) function to (hopefully) make the responses faster or at the very least easier to read
* Searched for fonts and messed around with linking external fonts in HTML documents as well as scripts

### 3/8
* Did some testing to make sure stylesheets linked correctly, turns out endpoints need to be set up for _everything_
  * Set up endpoints and error handling for stylesheets, scripts, images, and favicon(s)
  * Some browsers (Firefox) won't accept server responses if specific HTTP packet header properties are not set, so for all CSS documents the 'Content-Type' property is set to 'text/css' and for JS documents it is set to 'application/javascript'. These are also defined by standards which are referenced in the MDN documentation
* Should probably be setting response headers with the [`@after_this_request`](https://flask.palletsprojects.com/en/1.1.x/api/#flask.after_this_request) decorator, so this will be kept in mind as I refactor the code

### 3/4
* Got a basic server started with flask, serves placeholder pages at the moment, but these can be easily replaced/added when the front-end starts to come together
  * The index (home page), and 404 page are the only endpoints working at the moment
* Assembled a list resources and documentation for HTML, CSS, Python, and Flask (will update these more as we incorporate more things)

### 3/2
* Created and assigned tasks for sprint 2, started looking into flask as a means of setting up a back-end server for the system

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