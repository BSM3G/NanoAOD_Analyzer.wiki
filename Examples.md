In this page you will find some examples that can help you understand how to interact with the Analyzer framework when you are first starting to use it.

## Example 0: Z->mu^{+}mu^{-} control region (standard candle)

_Author_: Savanna Starko (savanna.r.starko@vanderbilt.edu).

In order to test the framework, this exercise is written with the standard candle Z->mu+mu- in mind as an example exercise. If you have another control region in mind, set your PartDet files, and skip to the end of this exercise. 
### Setting up your configuration files
-   **Navigate to `NanoAOD_Analyzer/PartDet`.**
-   **Edit `Cuts.in`**:
    -   Open the file with emacs or another editor of your choosing.
        *Note: The instructions below will be for emacs.*
        -   Execute ```emacs -nw Cuts.in```. This command will open the `Cuts.in` file within emacs in your terminal to edit.
           <br/> The option ```-nw``` stands for _no window_. <br/>
    -   Do not touch any of the Gen values (`NGen<Particle>`) at the beginning; we’re not
        ready for that yet.
    -   Set `NRecoVertex` bounds to 1 and -1, meaning that we require at least 1 good reconstructed vertex.
        > This is because in our syntax, -1 will represent infinity; thus, the bounds on the vertices are 1 to infinity. 
    -   For `NRecoMuon1` and `NRecoMuon2`, we require exactly 2 by changing both limiting characters to 2 in the file. Thus, our two lines should appear as `NRecoMuon1 2 2` and `NRecoMuon2 2 2`.
    -   Set `NDiMuonCombinations` bounds to 1 and -1 since we are dealing with a muon-antimuon (mu+mu-) event. This asks for at least one good dimuon pair.
    -   Set the MET cut bounds to 0 and -1 since this event has no real MET.
        > A boolean value of `0` here on the MET cut indicates that no discriminating cut on the MET is being made.
    -   Set `NRecoTriggers1` to 1 and -1.
    -   Place `***` preceding `NRecoVertex`, `NRecoTriggers1`,`NRecoMuon1`, and `NDiMuonCombinations` to specify that you wish to view these folders in the cut-flow.
        > No other cuts should be turned-on at this point. That is, if you see bounds set on any other cut in the `Cuts.in` file, set the bounds to 0 and -1.
    -   Place the cuts in this respective order in the file: `NRecoVertex`, `NRecoTriggers1`, `NRecoMuon1`, and
        `NDiMuonCombinations`. Make sure still that `NRecoMuon2` appears between `NRecoMuon1` and `NDiMuonCombinations` even though we are not printing the folder/histograms for `NRecoMuon2`. You want to ensure that you make cuts on the muon identification *before* you decide what a DiMuon pair should look like.
        -   If you need to move a line, go to the beginning of that line.
        -   Execute `Ctrl k`. That kills the entire contents of that line and places it in the kill ring.
        -   Backspace to remove the space left behind by the killed line.
        -   Navigate to the end of the line after which you’d like your text placed.
        -   Hit enter and execute `Ctrl y` to reinsert the killed text. `Ctrl y` reinserts the latest chunk of text from the kill ring, i.e. what you had just killed.
    -   Save the file before moving onward.

-   **Edit `Muon_info.in`**:
    -   Set the `SmearTheParticle` to 0 since we will not consider smearing until we explicitly incorporate detector resolution effects.

    -   Set `MatchToGen` initially to 0.

    -   For `Muon1`, set a pT lower bound of 30.0 and an $|\eta|$ bound of 2.1.

    -   For `Muon1`, set `DoDiscrByTightID` and `DoDiscrByIsolation` to 1.
        >   The TightID is more stringent on identifying muons than a
            LooseID would be. Discriminating by isolation relates to how
            we identify a full track belonging to a particular particle.

    -   Set `DiscrByMetMt` to 0 since Z->mu^{+}mu^{-} has no real MET.

    -   Set the cuts on `Muon2` match those on `Muon1`.

    -   Save the file before moving onward.

-   **Edit `DiParticle_info.in`**:

    -   Set ‘DiscrByDeltaR’ to 1 for `DiMuon`.

    -   Leave `DiscrByOSLSType` on `OS`.

        >   We want our muons to have opposite signs for this event. Since we target production via the Z boson, this means that our muons should be OS. Otherwise, we might pick up other unnecessary backgrounds. For instance, a diboson event with two W^{+} particles could give us two positively-charged muons; this is an event we will reject.

    -   Set `DiscrByCosDphi_DeltaPtAndMet` to `false`.

    -   Set `DiscrByMassReco` to `true`. We did not specify the
        calculation mechanism by putting `NONE` after
        `HowCalculateMassReco`. This sends it to a default calculation
        (think E^{2}-p^{2}).

    -   Set a mass cut of 80.0 to 100.0 GeV.

    -   Save the file before moving onward.

-   **Edit `Run_info.in`**:

    -   Set `CalculatePUSystematics` to `false`; we won’t be applying those yet.

    -   *For this example exercise, we will run interactively over a single Z->LL MC file corresponding to 2016*. Set up the appropriate pileup root files to run with the most recent data and MC, matching what is given on the table [here](https://github.com/VandyHEP/NanoAOD_Analyzer/wiki/Installation#pileup-weights).
  
    -   Set the first and second `Trigger1` requirements to `HLT_IsoMu24`.

        >   Level one (L1) triggers accept a broader range of events than, let’s say, level three triggers (L3 or HLT).

    -   Set `DiscrByMet` to `false`; we have no real MET.

    -   Save the file before moving onward.

-   **Edit `Hist_entries.in`**:

    -   The columns represent a particular histogram, the number of bins, and the limits on the x-range.

    -   Make sure that the `Events` histogram is filled.

    -   Set `FillMuon1` to 1.

    -   Set `FillDiMuon` to 1.

    -   Save the file before moving onward.

### Running interactively
Before going ahead, make sure your Analyzer was built correctly. We will run locally over a single MC root file from a Z->LL (or more commonly known as DY+Jets) sample for 2016:
```
root://cmsxrootd.fnal.gov///store/mc/RunIISummer16NanoAODv6/DYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/NANOAODSIM/PUMoriond17_Nano25Oct2019_102X_mcRun2_asymptotic_v7_ext2-v1/100000/A3AAE4A7-E384-8449-8C4E-E3473A20D211.root
```
This file contains 144551 "raw" MC events, i.e., these are events straight out from the event generator. To run the analyzer:

```
./Analyzer -in root://cmsxrootd.fnal.gov///store/mc/RunIISummer16NanoAODv6/DYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/NANOAODSIM/PUMoriond17_Nano25Oct2019_102X_mcRun2_asymptotic_v7_ext2-v1/100000/A3AAE4A7-E384-8449-8C4E-E3473A20D211.root -out Ztomumu2016.root
```
While running you should see something like this:
```
Analyzer: Inputfilelist root://cmsxrootd.fnal.gov///store/mc/RunIISummer16NanoAODv6/DYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/NANOAODSIM/PUMoriond17_Nano25Oct2019_102X_mcRun2_asymptotic_v7_ext2-v1/100000/A3AAE4A7-E384-8449-8C4E-E3473A20D211.root
Analyzer: Outputfile Ztomumu2016.root
setup start
------------------------------------------------------------ 
Copying minimal original trees from input files:
File: root://cmsxrootd.fnal.gov///store/mc/RunIISummer16NanoAODv6/DYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/NANOAODSIM/PUMoriond17_Nano25Oct2019_102X_mcRun2_asymptotic_v7_ext2-v1/100000/A3AAE4A7-E384-8449-8C4E-E3473A20D211.root
Warning in <TClass::Init>: no dictionary for class ROOT::TIOFeatures is available
Processing key: 
	tag
	Events
	LuminosityBlocks
	Runs
	MetaData
	ParameterSets
Finished copying minimal original trees.
------------------------------------------------------------ 
TOTAL EVENTS: 144551
 ---------------------------------------------------------------------- 
Full list of triggers to be probed: 
HLT_IsoMu24
 ---------------------------------------------------------------------- 
Setting DeepTau ID algorithm (DeepTau2017v2p1).
-----------------------------------------------------------------------------------------
Setting up the b-jet scale factors... 
B-jet ID algorithm selected: DeepCSV
Working point selected is: medium
Done. 
-----------------------------------------------------------------------------------------
This is MC if not, change the flag!
WJets not needed. They will be deactivated!
Cuts being filled: 
eRElec1   eGBJet   eGMatchedHadTau   eGHadTau   eGW   eGZ   eGElec   eRTrig1   eRVertex   eRJet1   eRTau2   eRTau1   eR2ndJet   eGen   eR1stJet   eRJet2   eGTau   eRBJet   eRMuon1   eGMuon   eDiMuon   eRMuon2   
setup complete

New file!
0 Events analyzed 0% done
1 Events analyzed 0.00069% done
2 Events analyzed 0.0014% done
3 Events analyzed 0.0021% done
4 Events analyzed 0.0028% done
[...]
```
When the Analyzer is done, open your root file and browse through the contents by typing:
```
root -l Ztomumu2016.root
```
then, once ROOT is initialized:
```
new TBrowser
```
Explore the structure of the output file as well as the distributions inside of each folder. Try to make sense of them and make sure to understand the information there. Once you feel comfortable, you are ready to run this exercise on a larger scale, i.e., on the LPC cluster. 
### Running on the LPC cluster
The continuation of this exercise is to run over a full set of MC samples using the Submission framework. The instructions to do so can be found [here](https://github.com/VandyHEP/NanoAOD_Submission/wiki/Installation-and-examples). 

(*) **About 2017 MC pileup weights**: Due to a bug in MC production, some MC samples have pileup distributions that are different to that in `mc2017_pileup_Dec2018reReco.root`. A new functionality has been added to the Analyzer to deal with this and it is discussed [here](https://github.com/VandyHEP/NanoAOD_Analyzer/wiki/Configuration-files#special-mc-pu-calculation-2017-mc).