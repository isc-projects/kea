# How we would like patches made

## Size and scope of a fix

The fix should be as narrow as possible. Change only the fault function, no refactoring unless it's
really necessary.

## Code style

Follow the general style of the changed file.

Add comments explaining why the chance is necessary and what problem it fixes.

Kea is a portable software that runs at least on Linux, MacOS, FreeBSD, OpenBSD and NetBSD
with possibly other systems supported. Try to avoid constructs that might pose portability
issues.

## Tests

Add test if possible. Avoid creating new test files and extend existing ones if possible.
Tests are located in the tests/ sub-directory for each directory containing C++ sources.

There are shell tests (see *_tests.sh.in), but those are usually limited and changing them
should be avoided, unless really necessary.

## Branch and commit message

If committing code, please commit the fix as one commit and tests as a separate commit.
If gitlab issue is opened, the commit message should start with [#{id-of-the-gitlab issues}]

The first line of a commit message should be up to 50 characters long and should not
end with a dot.

Feel free to provide extra details in follow-up lines.
