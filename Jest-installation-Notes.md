* Jest = unit testing
* Install Jest  ( npm install jest --save-dev )
* Start using by placing tests in a __tests__ folder, or naming test files .spec.js / .test.js
* Add test command in package.json 
* { "scripts": {
*  	 "test": "jest"
*   } }
* Optional: configure Jest to show test coverage 
* { "scripts": {
*   "test": "jest --coverage",
*   "test:watch": "jest --watch"
*   } }
* Coverage creates a "coverage" file where you can see uncovered code by opening coverage/lcov-report/index.html
* Add the following to .gitignore:
* Node_modules
* Coverage
* Use npm test to run unit tests