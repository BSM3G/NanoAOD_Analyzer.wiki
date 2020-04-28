## Welcome to the NanoAOD_Analyzer wiki! 

In this wiki page you will find all the information needed to install, setup and use the nanoAOD Analyzer framework for your analysis. Also, modifications, new features and instructions on how to use them can be found here. 

If you have suggestions or need more information, please contact any of us: Brandon Soubasis (brandon.j.soubasis@vanderbilt.edu), Brenda Fabela (brenda.fabela.enriquez@vanderbilt.edu), Klaas Padeken (padeken@cern.ch).

## Installation

At the moment we run our Analyzer framework at the Fermilab LPC cluster. Instructions on how to get and set up your computing accounts and run the Analyzer framework there can be found at the [NanoAOD Submission wiki page](https://github.com/VandyHEP/NanoAOD_Submission_052019/wiki).

### Setting up your CMSSW working area

For the instructions below, we assume you already have an LPC account. From your terminal:
* Log into the Fermilab LPC cluster SL7 machine and go to your `nobackup` area:
```
ssh -XYt <username>@cmslpc-sl7.fnal.gov
cd ~/nobackup
```
* Get a new CMS environment:
```
export SCRAM_ARCH=slc7_amd64_gcc630
source /cvmfs/cms.cern.ch/cmsset_default.sh
cmsrel CMSSW_10_2_18
cd CMSSW_10_2_18/src
cmsenv
```
### Setting up your GitHub account
If you **do not have** a GitHub account:
* Go to [github.com](github.com) and create a new account: acquire a username and password to go with said account.
* Go to the "How do I suscribe..." page of the following URL: [http://cms-sw.github.io/cmssw/faq.html](http://cms-sw.github.io/cmssw/faq.html)
* Click on "Register in GitHub your ssh key".
* Check for existing ssh keys in your LPC area: `ls ~/.ssh`
* In case you don't have ssh keys, generate a new one: `ssh-keygen -t rsa -C <email>`
* Hit enter when prompted to select file save location.
* Enter and establish a passphrase. Write down and keep this information in a secure place.
* Add the new ssh key to GitHub following the instructions [here](https://help.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account).

When you get your GitHub account or if you **already have** one:
* Configure your GitHub username at LPC: 
```
git config -global user.github <username>
```
* Set up the CMSSW Git repository. This will be helpful if you need to checkout CMSSW packages later: 
```
git cms-init
```

**Now, you are ready to install the NanoAOD Analyzer framework:**

* Clone the NanoAOD_Analyzer GitHub repository in your `CMSSW_10_2_18/src` area:
```
git clone https://github.com/VandyHEP/NanoAOD_Analyzer.git
```
* Go to the new directory for the Analyzer and compile it with `make`:
```
cd NanoAOD_Analyzer/
make -j8
```

***

## Running the NanoAOD Analyzer 

### Description
There are three main components of the Analyzer
* `src/`: This is the source code of the Analyzer, where particle definitions, functions that apply the desired selections, fill the histograms and write the final output root files are written.
* `PartDet/`: In this folder reside all the configuration files where the analyzed objects are defined, event selections and output distributions are set up.
* `Pileup/`: Pileup distributions for data and MC are stored, as well as the golden JSON files for each data-taking campaign and files related to different corrections like b-tagging scale factors.

### Running interactively
To test that your Analyzer is working properly before submitting any jobs to the grid, check that the cuts you set up in the configuration files are being applied correctly, etc., you can run the Analyzer interactively with:
```
./Analyzer -in <inputfilename>.root -out <outputfilename>.root -C <path_to_PartDet> -y <year>
```
By default, the option `-C` is `./PartDet`, `-y` is `2016`, so you don't always need to specify them when running quick tests. If you do not want to run over the full input sample, add the option `-t`:
```
./Analyzer -in <inputfilename>.root -out <outputfilename>.root -C <path_to_PartDet> -y <year> -t
```
For example,
```
./Analyzer -in root://cmsxrootd.fnal.gov///store/mc/RunIISummer16NanoAODv6/TT_TuneCUETP8M2T4_13TeV-powheg-pythia8/NANOAODSIM/PUMoriond17_Nano25Oct2019_102X_mcRun2_asymptotic_v7-v2/20000/35CE4B6A-2C53-D544-B50B-53A54910AB7D.root -out test.root -t
```
Here, since my input file corresponds to the 2016 MC campaign, I did not specify the year and I'm using whatever configuration files are stored at `PartDet`. If I were to run over a 2017 MC sample with a set of configuration files in a folder called `MyPartDet`, then the syntax will be:
```
./Analyzer -in root://cmsxrootd.fnal.gov///store/mc/RunIIFall17NanoAODv6/TTToSemiLeptonic_TuneCP5_PSweights_13TeV-powheg-pythia8/NANOAODSIM/PU2017_12Apr2018_Nano25Oct2019_102X_mc2017_realistic_v7-v1/110000/0BD5AC15-90E4-AC47-BFBE-023E726B75CE.root -out test.root -y 2017 -C MyPartDet -t
```
### Examples
We compiled a set of set of simple examples to help you get acquainted with the framework:
* Example 0. The standard candle: Z->mumu control region.

### Running the NanoAOD Analyzer on the LPC cluster
Before starting submitting jobs to the LPC cluster, we recommend to get yourself familiar with the Analyzer framework by doing one of the following examples and run them interactively. When you feel confident and ready to start working in your analysis, please refer to the instructions found at the [NanoAOD Submission wiki page](https://github.com/VandyHEP/NanoAOD_Submission_052019/wiki).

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