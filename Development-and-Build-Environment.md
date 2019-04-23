# **Team DnD - DataMaster**

## Primary IDE 
PyCharm Community v. 2018.2.5

## Required Dependencies:
	Python 3.7: Compromises the code base for our backend.
        To install all dependencies (even ones not listed here),  run "pip install -r dependencies.txt" from the root directory.
		
	NPM: Used to run React, our primary frontend tool.
        To install all dependencies, run "npm install" from the 'dmsite/venv' folder.
		
## Unit Testing Framework 
PyTest
## Acceptance Testing Framework
RobotFramework
## Continuous Integration
TravisCI

## Accessing the Site:
To build the webpage, run the command `npm run build` (must be done before you can see the webpage)<br/>
To start the webserver, run this command from "dmsite/venv" folder:<br/>
	**Windows**: `py manage.py runserver` <br/>
	**MacOSX**: `python manage.py runserver` <br/>
	**All**: `python3 manage.py runserver` <br/>

Connect to the webpage using the URL: `localhost:8000`