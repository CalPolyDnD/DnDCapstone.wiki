# Team DnD - DataMaster

## Primary IDE - PyCharm Community v. 2018.2.5

## Required Dependencies:
	Python 3.7 with packages: (install from pip)
		Django==2.1.3
		pytest==4.0.1
		robotframework==3.0.4
	Python and Django comprise our primary backed as well as our webserver - they host the webpage.
		
	NPM with packages:
		React==16.6.3 (npm install create-react-app)
		ReactScripts=16.6.3 (npm install create-react scripts)
		FilePond==3.3.2 (npm install react-filepond filepond --save)
	NPM is needed to install React, which is what our webpages are based on.
## 		
## Unit Testing Framework: PyTest/unittest
## Acceptance Testing Framework: Cucumber
## Continuous Integration: TravisCI


To build the webpage, run the command "npm run build" (!!! must be done before you can see the webpage - server will throw an error otherwise !!!)
To start the webserver, run this command from 'dmsite/venv' folder:
	Windows: "py manage.py runserver"
	MacOSX: "python manage.py runserver"
	All: "python3 manage.py runserver"

Connect to the webpage using the URL: "localhost:8000"