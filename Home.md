## Welcome to the NanoAOD_Analyzer wiki! 

In this wiki page you will find all the information needed to install, setup and use the nanoAOD Analyzer framework for your analysis. Also, modifications, new features and instructions on how to use them can be found here. 

If you have suggestions or need more information, please contact any of us: Brandon Soubasis (brandon.j.soubasis@vanderbilt.edu), Brenda Fabela (brenda.fabela.enriquez@vanderbilt.edu), Klaas Padeken (padeken@cern.ch).

## Installation

At the moment we run our Analyzer framework at the Fermilab LPC cluster. Instructions on how to get and set up your computing accounts and run the Analyzer framework there can be found at the [NanoAOD Submission wiki page](https://github.com/VandyHEP/NanoAOD_Submission_052019/wiki).

## Advanced topics

### NanoAOD Analyzer versions
**Latest NanoAOD Analyzer version updated on: <month> <day>, <year>.**

To make sure you are working with the latest version, type the following commands in your `NanoAOD_Analyzer` directory:
```
git pull 
git checkout master
```
To know what are the latest modifications, check the Update notes page.

### Configuration files
A detailed description of the options in each configuration file can be found in the ConfigFiles page.

### Special Analyzer
There is an option to run a Special Analyzer, which uses most of the functionalities of the main framework but that can be modified by the user to create simpler analysis or add new functionalities that do not exist currently in the main framework. If you are interested in using this option, please check the SpecialAnalyzer page.

## Useful links