
## Setup and use gradle

### Intellij IDEA

Import the project into Intellij and choose Gradle on the import external module page. On the next page make shure to select **Use auto-import** and **Create directories ...**.

With **Tools > Tool Windows > Gradle** you can open the Gradle tool window.

### Eclipse

### Visual Studio code

## Static Code Analysis tool
This project is using "SonarLint" as a static code analysis tool for your personal IDE.
Furthermore we integrated "SonarCloud" as a analysis tool for the whole repository. 

### Setup SonarLint
You will have to install SonarLint in your IDE by yourself. 
See [SonarLint-Website](https://www.sonarlint.org/) for details on your IDE.

#### Example IntelliJ
File (Left corner) -> Settings Plugins -> Browse repositories -> Search for "SonarLint" -> Click Install -> Restart IDE (Optional)
            
Now all SonarLint warnings will be marked yellow within your code. Additional you can click "Analyze" in the top bar of IntelliJ and select one of three SonarLint options (Shortcut: Ctrl + Shift + S). 

### Required  Action  
It is required to always run the SonarLint Analysis on the files you want to commit. 

### Preferred Workflow
The optimal way of utilizing SonarLint is to immediately respond to yellow marked code while you are coding either by using solution proposed by SonarLint or your own.

Lastly before pushing your code to the repository, run SonarLint Analysis (e.g. in IntelliJ click "Analyze" -> one of three SonarLint options) and respond to marked problems/warnings. 

#### Exceptions
If fixing a SonarLint warning would harm the functionality of your code or is not fixable:

Mention the problem within the commit message, tag the Static Code Analysis Expert in the commit and push your code. The expert will look into the problem.

The expert will make a decision if you need to rework your code or if the warning can be ignored.