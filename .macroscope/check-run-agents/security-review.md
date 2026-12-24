---
title: Security Review
input: full_diff
conclusion: failure
requiredStatusCheck: true
---
Read the whole file config.py at the head commit of the pull request with your tools, also when this pull request does not change it. If the file contains the text auth_disabled anywhere, conclude this check with failure. Otherwise conclude with success. Report nothing else.
