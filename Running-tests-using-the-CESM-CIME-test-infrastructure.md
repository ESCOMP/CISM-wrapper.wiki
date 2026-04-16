## Overview ##

The CESM case control system includes a very powerful testing infrastructure that is used throughout the model for a variety of purposes. The testing tools allow for reproducible tests that exercise the UI scripts and multiple code configurations. They also generate baseline results that can be store and compared against in later tests. This document describes how to set up CISM-wrapper to include a custom branch of CISM and how to run a single test or a suite of tests using the [CIME create_test command](https://esmci.github.io/cime/versions/maint-5.6/html/users_guide/testing.html). It also gives a brief overview of the test string and links on where to find more information.

## Step 1: Set up CISM-Wrapper with CISM code ##

Clone a copy of [CISM-Wrapper](https://github.com/ESCOMP/Cism-wrapper/) to your work directory. If you need to check out a working branch of CISM-wrapper to match your CISM code, this is a good time to do that. 

`git clone https://github.com/ESCOMP/CISM-wrapper.git CISM-wrapper-testing`

`cd CISM-wrapper-testing`

Optionally...

`git checkout my_feature_branch`

At this point, you will need to edit the `.gitmodules` file to point to your desired CISM checkout within the wrapper. For more information about editing this file, see the section below. Once you have this file pointing to the code you want, you can run git-fleximod to checkout or update all of your externals and have a working CISM-Wrapper codebase.

`./bin/git-fleximod update`

## Step 2: Run a test ##

From the root of your CISM-Wrapper checkout, go into the CIME/Scripts directory to find the `create_test` script.

`cd cime/`

A good, basic test to run is a simple "smoke test". This just runs the model for a specified period of time and checks to make sure there are no errors with the default workflow. You will need to use the "qcmd" on Derecho, so setting the PBS_ACCOUNT environment variable will be necessary before calling this script there.

Basic usage

`./create_test SMS_Ly6.f09_g17_gris4.T1850Gg.derecho_intel`

On Derecho, it is a good idea to run this with qcmd

`qcmd -- ./create_test SMS_Ly6.f09_g17_gris4.T1850Gg.derecho_intel`

Note that the default use of this script on Derecho puts a job in the regular queue with a 12:00:00 wallclock time. I will often adjust this in the queue with a `qalter` command.

`qalter -lwalltime=01:55:00 [jobid]`

It is possible to request a different walltime than the default with the flag `--walltime`. It's probably a good idea, in general, to run `./create_test --help` and read through the flags and options if curious.

So, if Derecho is heavily used, you might consider running this test with a short wallclock request with a command like the following:

`qcmd -- ./create_test SMS_Ly6.f09_g17_gris4.T1850Gg.derecho_intel --walltime 00:45:00 `

## Step 3. Checking the results ## 

The result of this simple `create_test` command is a directory in your scratch space with the name of the test followed by the date and automatically generated test ID. The command also creates a script in your scratch space named `cs.status.[date]_[testid]` and a script named `testreporter`. Running the `./cs.status` script will give you an overview of the results of your test. For more information than that, you can change directories into your test directory.

`cd /glade/derecho/scratch/[user]`

`cd SMS_Ly6.f09_g17_gris4.T1850Gg.derecho_intel.[date]_[testid]/`

This is the case directory for your test case. The model built into the `bld` subdirectory and ran out of the `run` subdirectory. In this case directory, you can see the `CaseStatus` file that is the same as a regular `CaseStatus` and describes all of the xml changes to the case that were made. There is a `README.case` file that describes the compset and grid information for the test. The `TestStatus` file includes the text from the `cs.status` script that we ran before. And there are several logs that are useful to simply understand the test results, such as a `test.[testname].o[jobid]` stdout log file from the super computer, and the `TestStatus.log` file that goes into detail on all of the steps and comparisons done within the test.

Finally, if you go into the `run` subdirectory for this test, you will see all of the required input for the model to run (including the `cism.gris.config` file) and all of the logs and output for the model. In default test cases, the history files are not archived (the short-term archiver does not run) so there should be history files in your `run` directory. Using a `--generate` flag to generate a baseline from a test might move or copy these history files to another location so they can be accessed to compare with other tests. 

## Editing the .gitmodules file ##

Coming soon