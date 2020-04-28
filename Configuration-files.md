Here a more detailed description of the configuration files is given. We focus on those options that might be confusing to Analyzer users.

### Output files
Let's understand first the structure of our output files. After you run the Analyzer, you can explore what is in the output file by running:
```
root -l <outputFilename>.root
```
This file will have the following structure:
#### Trees from metadata (Events, LuminosityBlocks, MetaData, ParameterSets and Runs): 
These trees are copies of the original trees stored in the samples analyzed and contain a subset of the branches in them. Only one event is stored in each of these branches. They are kept for cross-checking purposes and future developments (for example, use the framework with CRAB).
#### Folders: 
These folders are made when reading `PartDet/Cuts.in` and represent the cutflow of our analysis. In each folder a copy of all histograms we chose to print in `PartDet/Hist_entries.in` is stored after applying the cut referred in the name of the folder. This is helpful to study how the distributions changed after one or a set of cuts are applied.

By default, the last significant cut (range is not [0, -1]) will be printed into a folder. To add folders, edit your `PartDet/Cuts.in` file adding `***` before the cut/folder you want to print without any intermediate spaces. For example, to print the NDiTauCombinations folder:
```
NRecoMuon1               0  -1
NRecoTau1                2   2
***NDiTauCombinations    1   2
NSusyCombinations        1  -1
NDiJetCombinations       0  -1
```
More details about `Cuts.in` and `Hist_entries.in` is given below.
#### Additional trees/folders:
New trees can be stored by filling them in the main Analyzer code or when using the Special analyzer.

## Configuration files
Currently, the relevant configuration files in the analyzer are: 

| General | Particle definitions | DiParticle combinations | Histograms | Systematics |
| ------- | -------------------- | ----------------------- | ---------- | ----------- |
|`Cuts.in`| `Electron_info.in`   | `DiParticle_info.in`    | `Hist_entries.in` | `Systematics_info.in` |
|`Run_info.in`| `Muon_info.in` | `ElectronJet_info.in` | `Hist_syst_entries.in` | | 
| `Gen_info.in` | `Tau_info.in` | `ElectronTau_info.in` | | | 
| | `Jet_info.in` | `MuonElectron_info.in` | | | 
| | `FatJet_info.in` | `MuonTau_info.in` | | |  

The files `ControlRegions.in` and `VBFCuts_info.in` are kept for historical reasons but are not part of the latest version of the Analyzer.