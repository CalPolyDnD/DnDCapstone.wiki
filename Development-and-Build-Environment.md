# **Team DnD - DataMaster**

## Primary IDE 
PyCharm Community v. 2018.2.5

## Required Dependencies:
	Python 3.7 with packages:
                boto3==1.9.57
                Django==2.1.3
                node==0.9.22
                numpy==1.15.3
                pandas==0.23.4
                pytest==4.0.1
                scikit-learn==0.20.0
                scipy==1.1.0
        To install all dependencies (even ones not listed here),  run "pip install -r dependencies.txt" from the root directory.

	Python and Django comprise our primary backed as well as our webserver hosting the webpage.
	PyTest is a Unit Testing framework, while RobotFramework is an Acceptance Testing framework.
		
	NPM with packages:
                React==16.6.3 (npm install create-react-app)
                ReactScripts=16.6.3 (npm install create-react scripts)
                FilePond==3.3.2 (npm install react-filepond filepond --save)
        To install all dependencies, run "npm install" from the 'dmsite/venv' folder.

	NPM is needed to install React, which is what our webpages are based on. ReactScripts is needed to run and build the react files.
	FilePond is a package used in tandem with React to make file uploads to remote servers.
		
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