Included in this page are the commands to run for the January 2021 version of the Run 2 HH->WWgg ntuple production. 

# 2017 Backgrounds 

The following commands should be run to produce ntuples of flashgg and Semi-Leptonic HH->WWgg specific backgrounds. This assumes an ntuple storage area similar to:

/eos/user/\<userLetter\>/\<userName\>/\<workingDirectory\>

and a flashgg working area simliar to:

/afs/cern.ch/work/\<userLetter\>/\<userName\>/private/\<flashggDirectory\>

***

## Clone Flashgg

Begin by changing to the directory where you will clone flashgg:

```bash
cd /<FlashggWorkingDirectory>
```

Then clone the HHWWgg development branch of flashgg which is done in a similar fashion to the dev_legacy_runII branch:

```bash
export SCRAM_ARCH=slc7_amd64_gcc700
cmsrel CMSSW_10_6_8
cd CMSSW_10_6_8/src
cmsenv
git cms-init
cd $CMSSW_BASE/src 
git clone -b HHWWgg_dev https://github.com/atishelmanch/flashgg.git
source flashgg/setup_flashgg.sh
```

If everything now looks reasonable, you can build:

```
cd $CMSSW_BASE/src
scram b -j 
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

## Setup Voms Proxy

To access grid files to run the tagger on, you must run the following commands:

```bash
cmsenv
voms-proxy-init --voms cms --valid 168:00
```

after the voms command, you should receive an output similar to:

```bash
Created proxy in /tmp/x509up_u95168
```

to set this proxy to your X509_USER_PROXY environment variable for the example above, simply use the command:

```bash
cd $CMSSW_BASE/src/flashgg
. MetaData/scripts/proxy.sh x509up_u95168
```

where x590up_u95168 would be replaced by whatever your proxy name is.

## Test on Low Number of Events

Assuming you have a directory: /eos/user/\<userLetter\>/\<userName\>/\<workingDirectory\>, you can submit low events with:

```bash
cd flashgg
python Sub_Bkg_LowEvents.py --outDirec /eos/user/\<userLetter\>/\<userName\>/\<workingDirectory\>/\<lowEventsDirectory\>
```



## Full Production


