The runtime api code (aka, the code in `runtime/api`) has a documentation system. The documentation system we are using is called [Sphinx](http://www.sphinx-doc.org/en/stable/). In general, you should write docstrings for any modules or functions you write, and then Sphinx will automatically turn your docstrings into a slick and well organized documentation.

For a quick introduction to the syntax used, simply look at the existing documentation (for example `runtime/api/Gamepads.py`) or look at [this primer](http://www.sphinx-doc.org/en/stable/rest.html).

To build the documentation, simply `cd` into `runtime/api/doc` and run `make html.` The documentation will be generated and put into the `runtime/api/doc/_build/html` folder.