Included in this page are the commands to run for the January 2021 version of the Run 2 HH->WWgg ntuple production. 

# 2017 Backgrounds 

The following commands should be run to produce ntuples of flashgg and Semi-Leptonic HH->WWgg specific backgrounds. This assumes an ntuple storage area of:

/eos/user/\<userLetter\>/\<userName\>/\<workingDirectory\>

and a flashgg working area of:

/afs/cern.ch/work/\<userLetter\>/\<userName\>/private/\<flashggDirectory\>

***

Begin by changing to the directory where you will clone flashgg:

```bash
cd /<FlashggWorkingDirectory>
export SCRAM_ARCH=slc7_amd64_gcc700
cmsrel CMSSW_10_6_8
cd CMSSW_10_6_8/src
cmsenv
git cms-init
cd $CMSSW_BASE/src 
git clone -b HHWWgg_dev https://github.com/atishelmanch/flashgg.git
source flashgg/setup_flashgg.sh
cd $CMSSW_BASE/src
scram b -j 4
```

Depending on the status of the classes compared to the version of the classes_def.xml file, you may receive an error like:

```bash
error: class 'flashgg::HHWWggTag' has a different checksum for ClassVersion 39. Increment ClassVersion to 40 and assign it to checksum 1253491559
```

This can be fixed by updating the class version like so:

```bash
cd flashgg
scram build updateclassversion 
mv DataFormats/src/classes_def.xml.generated DataFormats/src/classes_def.xml
scram b -j
```
