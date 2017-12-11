Welcome to the TV-Automation wiki!

Here, user will find all the automation scripts for automating test cases for TV Attribution Tool.

11/12/2017
Currently, it contains automation framework scripts for:
1. Register (some work pending)
2. Login
3. Logout (some work pending)
4. Footer (some work pending)

To run these scripts, user should have following tools installed as per the instruction here:
https://github.com/robotframework/RIDE/wiki/Installation-Instructions
1. Python(v2.7.8)
2. Selenium package: http://seleniummaster.com/sitecontent/index.php/selenium-robot-framework-menu/selenium-robot-framework-python-menu/191-selenium-robot-framework-installation-with-python
3. Robot framework(RIDE)
4. Chrome browser driver: https://chromedriver.storage.googleapis.com/index.html?path=2.33/

FAQs:
1. How to start robot framework: 
- type cmd or start cmd app-> command: ride.py 

2. How to install a browser driver e.g. chrome driver 2.33:
- download from https://chromedriver.storage.googleapis.com/index.html?path=2.33/
- unzip the file in downloads folder
- copy the driver file: chromedriver to C:\Python27

3. How to locate id of an element:
- click on an element-> right click to debug -> take its id

4. How to read xpath of an element in chrome
- https://stackoverflow.com/questions/28336216/how-to-get-xpath-in-chrome-that-is-same-as-selenium-xpath-in-firefox

5. How to run a robot script
- start RIDE-> open test suite -> locate the location of .robot files -> select a script (e.g. TV-Register.robot) -> open -> run
