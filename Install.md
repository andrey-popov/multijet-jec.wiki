This page documents installation of software. The procedure is not particularly elegant because the repository aggregates several independent pieces of code (and sparse check-out does not solve the problem).

First, clone the repository:
```bash
git clone git@github.com:IPNL-CMS/multijet-JEC.git multijet-JEC
```
Set up CMSSW installation in a different directory and add the PEC-tuples package as instructed [here](https://github.com/andrey-popov/PEC-tuples/wiki/InstallSoftware). Recommended version is indicated in [`CMSSW/README.md`](https://github.com/IPNL-CMS/multijet-JEC/blob/master/CMSSW/README.md). Then link directory `multijet-JEC/CMSSW` as `$CMSSW_BASE/src/Analysis/Multijet` and build CMSSW.

With this setup SCRAM will ignore the `python` subdirectory and will not add it to the search path for Python modules. A workaround is to manually link the `python` subdirectory as `$CMSSW_BASE/python/Analysis/Multijet`. The workaround [might not be needed](https://hypernews.cern.ch/HyperNews/CMS/get/edmFramework/3811/1.html) in CMSSW 10.