#### Table of Content

- [Home](#home)
- [WWAnalysisRun2 Framework](#wwanalysisrun2-framework)
	- [Analysis Full Chain](#analysis-full-chain)
    - [Machine Learning Studies](#machine-learning-studies)
- [General](#general)
	- [MiniAOD](#miniaod)
	
---

# Home

# WWAnalysisRun2 Framework

## Analysis Full Chain

1.  Need Bacon output root files
2.  Run WWAnalysisRun2: [WWAnalysisRun2 Framework](https://github.com/osWW-VBS/WWAnalysisRun2)

    1.  Hadd different root files using script [makeTxtFileForPlotting.py](https://github.com/osWW-VBS/WWAnalysisRun2/blob/bacon_80x_MuonPtScale/Scripts/makeTxtFileForPlotting.py)
    4.  Sort and append the path of root file in the text file created using previous step.
    5.  Hadd root files for background estimation using script : [hadd.py](https://github.com/osWW-VBS/WWAnalysisRun2/blob/bacon_80x_MuonPtScale/hadd.py)

3.  Background Estimation using : [EXOVVFitter Framework](https://github.com/osWW-VBS/EXOVVFitter)

    4.  Get Systematic shape and root file up/down for combine using script [GetAll_Systematic_Shape.C](https://github.com/ram1123/EXOVVFitter/blob/master/GetAll_Systematic_Shape.C)
    
4.  Get root file for combine: [https://github.com/osWW-VBS/PlottingCodes/tree/master/LimitCardGenerate](https://github.com/osWW-VBS/PlottingCodes/tree/master/LimitCardGenerate)

## Machine Learning Studies

1. Link of TMVA setup done for 2016 analysis : [link](https://github.com/osWW-VBS/TMVA_Studies)


# General

## MiniAOD

- [https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookMiniAOD#2017_and_2016_re_miniAOD_94X_ver](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookMiniAOD#2017_and_2016_re_miniAOD_94X_ver)

