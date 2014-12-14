How to Use SETTE
================

<a name="section1"></a>
## 1. Overview

This tutorial will demonstrate how to use SETTE. First, please download and build SETTE, its dependencies and the test generator tools (I'm an inline-style link](Install-Instructions#3-set-up-sette). After you are ready, open a terminal and switch to SETTE's directory (if you followed the tutorial, it is ```sette-tool```). Make sure that the ```sette.jar``` exists. If not, you have to build it with the ```./build.sh``` command. 

Before executing SETTE, the following artifacts must be provided:

* Code snippets (for example our code snippets)
* The executable of the tool you would like to use
* Appropriate configuration in the ```sette.properties``` file

The following figure demonstrates the main phases of SETTE. These are the phases of automatic evaluation:

1. ```generate```: since almost all tools require a customized environment to execution, a runner project shall be generated for each of them. This generation includes the copy of the corresponding source files and libraries, removing any dependency to SETTE (like SETTE annotations) from them and creating the files required by the tool (usually test-drivers and configuration files). 
2. ```runner```: this is the most time-consuming phase. It runs the tool on all of the code snippets separately in another process, thus SETTE will not affect the behaviour of the test input generator. All the raw outputs (standard and error output) are recorded during this phase.
3. ```parser```: parses the raw outputs (which were created in the latter phase) to a common XML format. During this phase it is also decided, whether the tool was terminated successfully, or it was not able to start (N/A), exited with an exception (EX) or reached the timeout (T/M). 
4. ```tests-generator```: generates a JUnit 3 test suite from the parsed output to make the code coverage analysis available.
5. ```tests-run```: runs all the tests with the generated inputs and calculates coverage for all the executions using JaCoCo.

![SETTE Phases & Artifacts](images/overview-artifacts.png)

## 2. Start SETTE for the first time

To start SETTE, run the ```./sette.sh``` command. It will display its menu and write information about the tools. If you see an error message, probably the ```sette.properties``` configuration file is not correct.

![SETTE's Menu](images/sette-menu.png)

Starting the ```snippet-browser``` scenario a GUI window is opened which displays the categorized code snippets and their basic information. 

![SETTE Snippet Browser](images/sette-snippet-browser.png)

## 3. Using SETTE to Evaluate Test Input Generator Tools

To evaluate a tool, you have to execute the formerly mentioned 5 phases respectively. After you select a scenario, you are asked for which tool you would like to use. After executing all the 5 phases, you can export the results to a CSV format and use it for further analysis. 

Please note that SETTE is in development phase, thus it sometimes display extra messages. If the application encounters an error, it stops, so other messages should be ignored by the user. If you have any problem with using SETTE, please do not hesitate to report an issue or contact us.





