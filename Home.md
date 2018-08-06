# next work

in order of priority:

## interactions with `mq`

* i received a report that if you run it on top of mq it "causes chaos" and work loss
* verify the issue, then detect if mq is in the mix and refuse to run
* as mq is deprecated, actual support for it isn't a priority

## windows support

_including, but not limited to:_

* paths and environmental vars
  * particularly with arc config discovery [.arcrc](https://github.com/phacility/arcanist/blob/9e82ef979e8148c43b9b8439025d505b1219e213/src/configuration/ArcanistConfigurationManager.php#L260), [arcconfig](https://github.com/phacility/arcanist/blob/9e82ef979e8148c43b9b8439025d505b1219e213/src/configuration/ArcanistConfigurationManager.php#L282)

* tempfile.NamedTemporaryFile doesn't work as expected on windows
  * vendor [mozfile.NamedTemporaryFile](https://hg.mozilla.org/mozilla-central/file/tip/testing/mozbase/mozfile/mozfile/mozfile.py#l314)

* arc requires a full path to the `EDITOR`, which is different from `hg`; find the editor on the path and update `EDITOR` if required

* reading a single char from the user needs to change to something like (via [stack overflow](https://stackoverflow.com/a/36974338/953)) but with a fallback to `readline()` mostly for IDE support:
```
def get_char():
    try:
        # for Windows-based systems
        import msvcrt  # If successful, we are on Windows
        return msvcrt.getch()
    except ImportError:
        # for POSIX-based systems (with termios & tty support)
        import tty, sys, termios  # raises ImportError if unsupported
        fd = sys.stdin.fileno()
        old_term_attrs = termios.tcgetattr(fd)
        try:
            tty.setcbreak(fd)
            return sys.stdin.read(1)
        finally:
            termios.tcsetattr(fd, termios.TCSADRAIN, old_term_attrs)
```

## git support

* crib from [phlay](https://github.com/mystor/phlay/blob/master/phlay)
  * maybe use `git stash` to avoid [fake_git](https://github.com/mystor/phlay/blob/master/phlay#L179)

## python 3

until [bug 636155](https://bugzilla.mozilla.org/show_bug.cgi?id=636155) is fixed we can't rely on python 3 being available.
right now we need to support both py2 and py3; once py3 is required to build firefox we can drop py2 support.
(the following day) that bug is now fixed.

# self-update and new releases

the self-updating code is simple; it queries [github's release api](https://api.github.com/repos/globau/arc-review/releases/latest) for the `published_at` timestamp, and will notify that an update is required if that timestamp is newer than the timestamp of the `review` script.

to create a new release, simply navigate to [the releases page](https://github.com/globau/arc-review/releases), click **draft a new release**, provide a new version number as the tag and title, and enter details in the description.  i strongly suggest limiting the description to user-visible changes only (ie. don't mention refactoring) and adding a link to the full list of commits since the previous tag.

# musings

_in no particular order_

* detecting no-op changes
  * currently every commit is submitted to phabricator each time, even if it hold no changes or fixup commits
  * we could store a file in `.hg`/`.git` that tracks a map of revisions to hash(es), and only submit if the hash changes
    * except this isn't enough, because the hash will change if any of a commit's parents are modified

* handling of fixup commits
  * consider `A -> B -> C`, already submitted to phabricator, and `A` needs a fixup commit
  * after the change this would look like `A -> A' -> B -> C`
  * the revision url in `A` should be manually copied into `A'`, this is the signal to the review script that this is a fixup to `A`
  * when review walks the commit stack, it should submit `A` as normal, then `A'` with the same base as `A` (ie. `A`' parent) updating the same revision

* stack reordering after the initial submission
  * building upon tracking hash(es) to revisions, store the order of the commits between submissions
  * using a currently non-existent phabricator api calls, remove the dependencies on the old revisions, submit the new stack with updated dependencies, then abandon orphaned revisions
  * first steps here are to chat with upstream about the missing api call

* add support for "test plan"
  * there's currently no way to set this, which can be useful to provide data to the reviewer
  * probably simplest to parse it out of the commit message, following arc's formatting

* support for bug-less needs to be added
  * only via the `NO BUG` marker in the commit description [as per the commit hook](https://hg.mozilla.org/hgcustom/version-control-tools/file/tip/hghooks/mozhghooks/commit-message.py#l26)
  * i don't think supporting `NO BUG` as a command line switch is the right thing to do; this is an override and its usage should be on the decline
  * when automatic bug creation happens then we can add a switch for that

* comments with an arc-modified commit description (ie. with `test plan`, `subscribers`, etc) should be handled better
  * currently they should be detected and rejected by this script
  * instead we should parse out the just the data we need (title, body, reviewers, bug-id, and maybe test plan) and reformat to follow mozilla standards

* validate reviewers prior to submission
  * valid as per phabricator
  * call `arc call-conduit {blah}`
  * maybe checking their status in bugzilla?  [bug 1320976](https://bugzilla.mozilla.org/show_bug.cgi?id=1320976)

* more unit tests
  * functions that are standalone should be unit tested, current coverage is very minimal

* hook up to circle-ci