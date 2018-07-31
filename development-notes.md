# next work

in order of priority:

## windows support

_including, but not limited to:_

* paths and environmental vars
  * particularly with arc config discovery [.arcrc](https://github.com/phacility/arcanist/blob/9e82ef979e8148c43b9b8439025d505b1219e213/src/configuration/ArcanistConfigurationManager.php#L260), [arcconfig](https://github.com/phacility/arcanist/blob/9e82ef979e8148c43b9b8439025d505b1219e213/src/configuration/ArcanistConfigurationManager.php#L282)

* tempfile.NamedTemporaryFile doesn't work as expected on windows
  * vendor [mozfile.NamedTemporaryFile](https://hg.mozilla.org/mozilla-central/file/tip/testing/mozbase/mozfile/mozfile/mozfile.py#l314)

* arc requires a full path to the `EDITOR`, which is different from `hg`; find the editor on the path and update `EDITOR` if required

## git support

* crib from [phlay](https://github.com/mystor/phlay/blob/master/phlay)
  * maybe use `git stash` to avoid [fake_git](https://github.com/mystor/phlay/blob/master/phlay#L179)

## python 3

# self-update and new releases

the self-updating code is simple; it queries [github's release api](https://api.github.com/repos/globau/arc-review/releases/latest) for the `published_at` timestamp, and will notify that an update is required if that timestamp is newer than the timestamp of the `review` script.

to create a new release, simply navigate to [the releases page](https://github.com/globau/arc-review/releases), click **draft a new release**, provide a new version number as the tag and title, and enter details in the description.  i strongly suggest limiting the description to user-visible changes only (ie. don't mention refactoring) and adding a link to the full list of commits since the previous tag.

# musings

* detecting no-op changes
  * currently every commit is submitted to phabricator each time, even if it hold no changes or fixup commits
  * we could store a file in `.hg`/`.git` that tracks a map of hash(es) to revisions, and only submit if the hash changes

* handling of fixup commits
  * consider `A -> B -> C`, already submitted to phabricator, and `A` needs a fixup commit
  * after the change this would look like `A -> A' -> B -> C`
  * the revision url in `A` should be manually copied into `A'`, this is the signal to the review script that this is a fixup to `A`
  * when review walks the commit stack, it should submit `A` as normal, then `A'` with the same base as `A` (ie. `A`' parent) updating the same revision

* stack reordering after the initial submission
  * building upon tracking hash(es) to revisions, store the order of the commits between submissions
  * using a currently non-existent phabricator api calls, remove the dependencies on the old revisions, submit the new stack with updated dependencies, then abandon orphaned revisions