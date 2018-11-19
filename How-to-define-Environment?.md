You should know to the **job parameter** and **client command** before define environment.

 A sample **"client command"** used in WEB products is shown follow:

```
 java -jar L:\lib\TEDAMSelenium\tedam-selenium-1.0.jar browser!equals!$browser url!equals!$url timeRecording!equals!$timeRecording testSetId!equals!#testSetId testCaseId!equals!#testCaseId #testSteps
```
Client command consists of two parts:<br>
* Executable file information of the application that the user wants to run<br>
* Parameter names and values to be pass to the application<br>

When we look at the example command, the application that the user wants to run is **"tedam-selenium-1.0.jar"**.<br>
The parameters required for this jar file to work:  
```
"browser!equals!$browser url!equals!$url timeRecording!equals!$timeRecording testSetId!equals!#testSetId testCaseId!equals!#testCaseId #testSteps"
```
### What is the Job Parameter?
When we look at the these parameters, there are two types of parameters. The parameters which start with **#** are pre-defined parameters that are in TEDAM. The parameters which start with **$** are the parameters that the user wants to generate different parameters for each job. These are called **"Job Parameters"** in TEDAM.
### What is the Environment?
These are the “job parameter” groups of values selected by the user for each job.<br>
For example, **“chrome test”** environment can be defined with values ``"browser:chrome, url:test.logo.com.tr, version:1.3, timeRecording:true"`` ; also **“ie test”**  environment can be defined with ``"browser:ie, url:test.logo.com.tr, version:1.3, timeRecording:true"`` values.<br>
The user can run any application with desired parameters through dynamic structure of the environment logic.

