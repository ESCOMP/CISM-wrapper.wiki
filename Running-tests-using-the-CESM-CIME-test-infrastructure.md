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



## Editing the .gitmodules file ##
