## Overview ##

The CESM case control system includes a very powerful testing infrastructure that is used throughout the model for a variety of purposes. The testing tools allow for reproducible tests that exercise the UI scripts and multiple code configurations. They also generate baseline results that can be store and compared against in later tests. This document describes how to set up CISM-wrapper to include a custom branch of CISM and how to run a single test or a suite of tests using the [CIME create_test command](https://esmci.github.io/cime/versions/maint-5.6/html/users_guide/testing.html). It also gives a brief overview of the test string and links on where to find more information.

