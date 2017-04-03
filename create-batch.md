# create-batch : job submitter to the KCMS batch clusters

create-batch is a script to submit jobs to the batch clusters available for the KCMS members - KISTI tier-3, CERN lxplus, KNU tier-2, etc. All of these farms are based on different batch system like condor, lsb or torque(PBS). Create-batch splits CMSSW batch jobs, create temporary workarea, prepare job configuration files and submit them to the batch system.

## Working examples 
### User data analysis
Prepare your usual cfg file (e.g, `myAnalysis_cfg.py`) and a text file with list of root files (e.g, `InputFiles.txt`).

```
create-batch --jobName MyAnalysis --fileList InputFiles.txt \
             --cfg myAnalysis_cfg.py --maxFiles 10
```

Will create working directory `MyAnalysis` and job archive file (`job.tar.gz`), run scripts (`run_YOUR_JOB_NAME.sh`, `submit.jds` for condor system,...), etc will be located under this directory. Configuration files `job_000_cfg.py`, `job_001_cfg.py`, ... will be also available in the same directory, but they are only for debugging.

### Saving output files to storage elements
```
rfmkdir /store/user/$USER/MyAnalysis
create-batch --jobName MyAnalysis --fileList InputFiles.txt \
             --cfg myAnalysis_cfg.py --maxFiles 10 \
             --transferDest /store/user/$USER/MyAnalysis
```