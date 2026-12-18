## New release v2.0.4

Dear CRAN team,

This small updates an API endpoint. It also adds better batch processing
support by treating rejected requests as failed ones. This ensures that
a batch call does not time out on one call. Failed ones can be resubmitted.
I've also fixed the R6 clonable class warning.

Stats on code coverage and test routines remain the same as per previous
v2.0.3 release.

Kind regards,
Koen Hufkens

I have read and agree to the the CRAN policies at
http://cran.r-project.org/web/packages/policies.html

## test environments, local, CI and r-hub

- local Ubuntu 24.04 install on R 4.6.2
- Ubuntu 26.04 on github actions (devel / release / macos / windows)
- codecove.io code coverage at ~70%

## local / github actions CI R CMD check results

0 errors | 0 warnings | 0 notes
