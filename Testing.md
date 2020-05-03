# Testing
⬜ Unit  
⬜ Integration   
✅ Functional  

## Selenium (Functional)
* Uses Selenium WebDriver with Jasmine  
* Testing of Categories

Installing Selenium:  
* ```npm install selenium-webdriver```  
* ```npm install -g jasmine```  
* Download ChromeDriver (https://sites.google.com/a/chromium.org/chromedriver/downloads)
* ```npm install```
* ```npm test```

Problems fixed:
* I had problems finding the chromedriver download but I used the following to set the PATH  
 ```$env:Path += ";C:\Users\Sam Sixta\Downloads\chromedriver_win32"```  

Test File:  
✅ Campusshare_spec.js  

Files Passed:  
✅ LostAndFound.jsx  
✅ Misc.jsx  
✅ Skill.jsx  
✅ Textbooks.jsx  
✅ Transport.jsx  
✅ About.jsx  
✅ Categories.jsx  
✅ Navbar.jsx  
✅ SignIn.jsx  
✅ Slideshow.jsx  

What should happen if it passes:
![image](https://user-images.githubusercontent.com/32494159/80920233-0d596680-8d34-11ea-8105-7ae2fa6bdb56.png)  

## Mocha (Unit & Integration)
* Utilizes Chai assertion library
* Compares ShallowRenders and Snapshots

```npm test``` with the script ```mocha ./src/tests/**/*.test.js --require @babel/register --require ignore-styles --require 'src/tests/helpers.js'```
Requirements:
- [@babel/register](https://babeljs.io/docs/en/babel-register/) transforms jsx elements
- [ignore-styles]() disregards css files
- helpers.js imports chai statements as global variables

Test Files:
Listing.test.js  
LostAndFound.test.js  
Misc.test.js  
Skill.test.js  
Textbooks.test.js  
Transportation.test.js  
✅ About.test.js  
✅ Categories.test.js  
CreateAccount.test.js  
ForgotPassword.test.js  
✅ Home.test.js  
Landing.test.js  
Navbar.test.js  
Profile.test.js  
ResetPassword.test.js  
SignIn.test.js  
✅ Slideshow.test.js  


***
Known Issues:
Babel compiler
![Syntax Error in ReactS3.js](https://github.com/faqima01/SeniorProjectFrontend/blob/mocha/src/tests/images/signatureSyntaxError.JPG)
Mocha is a flexible testing framework, and requires a lot of customized setup. At this time we are not sure if the versions of Mocha and/or its dependencies are compatable with the current versions of Node and React; we have not been able to find a solution to the above issue.
