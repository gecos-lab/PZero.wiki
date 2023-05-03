# How to use Sphinx to generate automatic documentation

[Sphinx](https://www.sphinx-doc.org/en/master/) is a tool for generating automatic documentation, it uses the [reStructuredText](https://docutils.sourceforge.io/rst.html) markup language by default, and can read [MyST markdown](https://www.sphinx-doc.org/en/master/usage/markdown.html#markdown) via third-party extensions. Both of these are powerful and straightforward to use and have functionality for complex documentation and publishing workflows. They both build upon [Docutils](https://docutils.sourceforge.io/) to parse and write documents.

***


## Installation from scratch:

1. Install sphinx and sphinx_rtd_theme

   ```
   conda/pip install sphinx sphinx_rtd_theme
   ```


2. Create 'docs' folder:
   ```	
   mkdir docs
   ```

3. Enter inside the folder and run sphinx-quickstart:
   ```	
   cd docs
   sphinx-quickstart
   ```

Edit "conf.py" file:
	- uncomment 
			import os
			import sys
			sys.path.insert(0, os.path.abspath('.'))
	
	- change from sys.path.insert(0, os.path.abspath('.')) to sys.path.insert(0, os.path.abspath('..'))
		this is for setting the parent folder as a sphinx source folder
	
	- add these extensions or more (optional except for the first one):
		extensions = [
    			'sphinx.ext.autodoc',
    			'sphinx.ext.viewcode',
    			'sphinx.ext.napoleon'
			]	

	- change html theme (optional):
		html_theme = 'sphinx_rtd_theme'


Return in the PZero folder:
	cd ..

Create auto-doc:
	sphinx-apidoc -o . ../pzero


Add 'modules' inside index "index.rst":
	.. toctree::
   	:maxdepth: 2
   	:caption: Contents:

   	modules

Generate html pages with documentation:
	make html

Everytime you modify the code and want to recreate the docs run this command before "make html":
	make clean html

Now you can open 'index.html' inside 'docs/_build/html' folder and see the docs!


Errors:
	Unexpected indentation.
	You can solve this issue by adding one newline after the first line of the comment title inside a function. 
	Also the comment """ must be in the first and in the last written line
	
	Ex.
	From this:
		error - Unexpected indentation:
		"""
		Generic widget for input of several variables.
		It takes as input:
		"""

	To this:
		"""Generic widget for input of several variables.

		It takes as input:"""

