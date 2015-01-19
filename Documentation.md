## Overview
[docco-husky](https://github.com/mbrevoort/docco-husky) will generate docs in a ./docs directory. 

## Installing docco-husky

To install via npm into your project:

	npm install docco-husky

Install globally:

	npm install -g docco-husky

##Bundle File

Just specifying public/js will generate docs for the bundle file. You can exclude this by being more explicit about which files to generate i.e public/js/components

## Generating docs

#### From a local install
	./node_modules/.bin/docco-husky server.js server-config.js public/js server
	
#### With a project name
	./node_modules/.bin/docco-husky -name "My Project" server.js server-config.js public/js server
	
#### With global install
	docco-husky -name "My Project" server.js server-config.js public/js server

