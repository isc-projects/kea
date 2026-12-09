# How we would like reports written

If possible, open issue on https://gitlab.isc.org/isc-projects/kea/-/work_items/new.
If the report might have security implications, please make sure the opened issue is confidential.

Please try to not combine multiple independent problems. It's OK to combine similar issues
together, especially if they affect the same part of the code.

Please report only issues that you are confident about. Do not report dubious issues or those
you suspect might be false positives.

## Layout and length

The description should start with a single paragraph briefly explaining the nature of the problem.

- e.g. "under one page, with these sections in this order: Summary, Affected versions, Reproduction, Suggested fix"

## What every report should state

If possible, follow the security_issue template in gitlab. Briefly, it should contain the following structure:

1. Summary: Brief (one paragraph) explanation of the problem.

2. Kea affected versions

   In particular, if this problem reproduces against latest master. Identify the master commit it was tested
   against.

3. Detailed description

4. Steps to reproduce

5. What is the current (buggy) behavior?

6. What is the expected (correct) behavior?

7. Impact

8. Environment, in particular the OS version, compiler version and other relevant information.

9. Acknowledgements if any

10. LLM status. If LLM or similar technologies were involved in creating the report, please
identify them.

## Style

Avoid lengthy text. Markdown is OK.
