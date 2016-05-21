<sup>Last revision: 2016-05-21 by @FichteFoll</sup>

<!--
   This document utilizes semantic linefeeds:
   http://rhodesmill.org/brandon/2012/one-sentence-per-line/
-->

It is assumed
that you know about the `repository.json` file format.
See [`example-repository.json`](https://github.com/wbond/package_control/blob/master/example-repository.json).

It is also assumed
that you know what dependencies are,
how they can be included
and how they need to be structured.
See <https://packagecontrol.io/docs/dependencies>
and the examples linked on that page.

I recommend using a browser add-on
that turns plain text URLs into clickable links
for easier access to the referenced repository.
For FireFox,
I use [Linkificator](https://addons.mozilla.org/en-US/firefox/addon/linkificator).

Furthermore, I recommend keeping a list of standard replies handy.
More on this later.

---

#### Table of contents

<!-- MarkdownTOC depth=3 autolink=true bracket=round -->

- [Reviewing guidelines](#reviewing-guidelines)
  - [General procedure](#general-procedure)
  - [Reviewing a package addition](#reviewing-a-package-addition)
  - [Reviewing a repository addition](#reviewing-a-repository-addition)
  - [Reviewing a package change](#reviewing-a-package-change)
  - [Reviewing a dependency addition](#reviewing-a-dependency-addition)
- [Similar package(s) exist(s)](#similar-packages-exists)
- [Standard replies](#standard-replies)

<!-- /MarkdownTOC -->

---

## Reviewing guidelines

### General procedure

The following sections contain various procedures
that are required in order to pass the pull request check
and have the pull request merged.
If one or more of the checks fail,
you request the pull request author to clear the shortcomings.

After two weeks or more without a response,
you ping the PR author
with a comment like `@username ping`
and assign the `stale` label to the PR.

After another two weeks or more without a response,
you close the PR and assign the `timeout` label.
If the author does respond,
you remove the `stale` label
and the timer resets.
This procedure may not be repeated infinitely.

When merging,
use github's new "squash and rebase" merge
that can be selected in the merge button dropdown.


### Reviewing a package addition

1. Review the pull request.

   1. Check if the tests are passing.
      If they are not,
      make the PR author aware of the issue
      and potentially link to the error line on travis-ci.
      Beware that there may be scenarios
      where the tests are incomplete,
      so always review the changes briefly by yourself.

   2. Check if there are no commits
      that modify an entire file
      and have 1000+ lines changed.
      It will completely mess up the history.
      Request the PR author to fix this
      by squashing/reverting/opening a new PR.

      Note: This is not required anymore
      since github added a "squash and rebase"
      merge method, which you should use!

   3. As of Package Schema 3.0.0,
      branch-based versioning is not accepted anymore for new packages.
      Tags must be used,
      even for multi-branched releases
      for separate ST2 and ST3 versions
      or other platform-specific releases.
      There are examples for this
      in the `example-repository.json` file.

   4. Confirm that the user who authors the pull request
      has push access to the repo he wants to add.
      For an organization,
      check if the user is part of that organization
      or check if he pushed commits to the repo.

      If he does not have access,
      see if the repo's owner has given permission
      to adding the package to Package Control's default channel
      or get his acknowledgement in the pull request
      by mentioning him.

   5. Confirm that the package satisfies our
      [package naming policies](https://packagecontrol.io/docs/submitting_a_package#Step_2).

      Additionally,
      require the author to use an appropriate name
      that is not misleading regarding its functionality.
      `.sublime-completions` files do not provide "auto-completion",
      for example.

2. Review the package.

   1. Read the Readme
      and assure that you somewhat understand
      what it does.
      If there is no readme or you don't understand it
      (e.g. it's written in a language you don't understand),
      ask the PR author to add a readme,
      translate it to English
      (if the package has an international audience)
      or ask for an explanation.

   2. Search for similar or duplicate packages
      on <https://packagecontrol.io/>.
      If there are any,
      refer to the
      [Similar package(s) exist(s)](#similar-packag-s-exist-s) section.
      Be smart in your search terms
      or remember adding a similar package previously.

   3. Check that the repository has correctly formatted
      [semantic version](http://semver.org) tags
      with the appropriate prefix specified in the PR.
      If `"tags": true` is specified,
      both no prefix and `v` will be recognized currently.
      (https://github.com/wbond/package_control/issues/887)

   4. Check for specific files in the repository:

      1. `*.pyc`, `*.cache` binary files
         are auto-generated by Sublime Text
         and stored in the same folder in ST2.
         Unless the package does not ship the `.py` source files
         and is distributed in a "closed source" form,
         request the author to remove those files.

      2. The `.no-sublime-package` file should only be used
         if really necessary,
         since it [complicates overriding and modifying packages locally](https://packagecontrol.io/docs/customizing_packages).

         Such a file is only needed if
         (ordered by frequency of occurrence):

         - The package executes binaries
           included in the package itself
           using the `subprocess` module.
         - The package runs scripts
           included in the package
           using an external application,
           such as `node`.
         - The plugin code loads binary Python modules.
         - A bug in Sublime Text
           prevents a certain feature to work
           if in archived state (none known currently).

         It is not needed for bundling Python modules.
         Relative imports work in both ST2 and ST3
         (although differently for ST2 in the package's root folder).
         If a module uses numerous absolute imports
         to import parts of itself
         and an addition to `sys.path` is necessary,
         this also works if the package is archived
         because of Python's internal ziploader.

      3. `package-metadata.json` should not be present!
         Ask the author to remove it.

      4. If `messages.json` is present,
         check if it is correctly formatted
         (i.e. valid JSON,
         uses correct keys,
         specified files actually exist).
         ([docs](https://packagecontrol.io/docs/messaging))

      5. Python plugins that use ST's API
         **must** be in the root folder of the repository.
         Otherwise Sublime Text will not find them.

      6. Check if `dependencies.json`
         (and the dependencies specified) is valid
         and does not include arbitrary dependencies from pypi,
         for example.

   5. If a package does not define Python plugins,
      it is generally compatible with all OSes.
      ST2&3 compatibility may depend
      but is usually the case.
      Point out if the pull request's requirements
      are too restrictive.

      `.sublime-syntax` support can be considered usable
      starting build 3092.
      If a package uses this resource type
      and does not make sense to be used without,
      request the requirements to be changed to `>=3092`.

   6. Optionally,
      review the source code of Python plugins.
      This step requires some expertise
      with the Sublime Text API
      and the Python language.

      Major:

      1. Verify that all (file) handles are closed.
         This is especially important with file locks on Windows.
      2. Check if the package considers
         being an archived package on ST3,
         for example if it opens files in the package dir
         using `open`.
      3. Check if package satisfies
         its install requirements compatibility-wise.
         (Does the code work on ST2/3?
         Windows?
         Does it perhaps work on more than specified?)
      4. Check whether a package is bundling dependencies
         that are also available as Package Control dependencies.
      5. Try to guess if a plugin is taxing on performance.
      6. Check for unnecessary usage of `sys.path`
         and suggest using relative imports if possible.

      Minor:

      1. If the package is cross-platform,
         check if it hard-codes forward slashes for file paths
         or assumes this to be the case.
      2. Point out general flaws in code
         or give tips.


### Reviewing a repository addition

1. If the package(s) contained in the repository
   are hosted on a supported provider
   (github, bitbucket)
   and do(es) not require special bundling,
   suggest to add the package(s)
   to one of the JSON files in the PCC repo directly.
   This has the advantage of easy batch-updates of packages.

2. As always, verify that the tests pass
   and review the changes briefly.

3. If you are unsure about the validity
   of the external repository file,
   run it through
   [PackageRepositoryTools](https://packagecontrol.io/packages/ChannelRepositoryTools)'s
   "Test Remote Repository" command.

3. Check if the URLs specified 404.


### Reviewing a package change

Generally the same steps
as for when adding a package apply,
except that you don't need to review the package
since it has already been done when it was added.
However,
there are a few additional things to consider
in certain situations.

- For a repository rename,
  check if the old repository URL redirects to the new one.
  If it does not,
  mention that github has a feature
  that allows renaming a repository,
  which adds HTTP 301 redirects to old URLs
  and preserves issues and pull requests
  and merge anyway.

- For a user rename,
  check that the old user (or repo) URL
  (e.g. `http://github.com/OldFichteFoll`)
  redirects to the new URL.
  This confirms that it was indeed a user rename
  and not a different user.

- For a package rename,
  (change of `name` attribute in package data),
  check if the old package name
  was added to the `previous_names` list.

- For a repository takeover,
  confirm that the original repository owner
  agrees to the takeover.
  This may be declared in the original's issue list for example.
  If you can not find such a declaration,
  mention the repository owner directly
  and also mention a two week deadline.

  After two weeks or more you may merge the takeover.

  For huge functionality changes,
  suggest to add an update message for the takeover.


### Reviewing a dependency addition

1. Review the pull request similar to a package addition.

2. Assert that the folder structure is valid
   (*modules* inside `all/`, `st3/` or `st3_linux_x64/` sub-folders).

3. If the repository contains `loader.py`,
   review it and use your best judgment
   (has not occurred yet).


## Similar package(s) exist(s)

See the [Standard replies](#standard-replies) section
for a short explanation on why duplicated packages are undesirable.

If one or more similar packages exist,
recommend to enhance one of the existing packages
and ask for reasons why a separate package would be needed.

When in doubt,
mention the package author(s) of the similar package(s)
and ask for their judgment or willingness for cooperation.

When the packages' use cases are *different enough*,
the authors are unable to come to come to an agreement
you may merge the package anyway.


## Standard replies

There are several ways available
for keeping the following snippets at hand any time.
Personally, I have them embedded in my clipboard manager of choice,
[ArsClip](http://www.joejoesoft.com/vcms/97/).

```md
You have to push a valid [semantic version](http://semver.org) [tag](http://git-scm.com/book/en/v2/Git-Basics-Tagging) (with optional leading `v`) to your repo.
```


```md
You can append commits to existing pull requests by pushing onto the branch you opened it from. Just FYI.
```

```md
When renaming you have to add the old name to a `previous_names` array.
```

```md
You'll need to change `"branch": "master"` to `"tags": true` and use [tags](http://git-scm.com/book/en/v2/Git-Basics-Tagging) to create releases and push valid [**semantic version**](http://semver.org) tags to your repo. As mentioned [in the docs](https://packagecontrol.io/docs/submitting_a_package#Step_4), we no longer accepts branch-based releases for new packages.
```

```md
We try to keep duplicated packages at a minimum because of several reasons, mainly:

1. If the feature provided is trivial, the user is prompted with different packages all achieving practically the same thing and confused about which they should use.
2. If the difference is trivial, the user is again confused about which they should use, but the package authors or maintainers are also effectively doubling their work (of maintenance). If they worked together on the same package (either by collaborating or by proposing pull requests), the community would be.
3. If one of the authors or maintainers can not keep maintaining his version of a package, it is abandoned. With two or more authors collaborating the chance of this happening is reduced.

There are exceptions to this rule in cases where developers simply can't or don't want to work together due to certain reasons, or the packages themselves are different enough in that they provide different use cases and would attract different users. However, there might also still be the option of combining these kind of packages by including functionality of one in the other.

Either way, there is no definitive objective criteria here.
```

```md
[Semantic versions](http://semver.org) consist of exactly three numeric parts.
```

```md
Note that, by default, pre-release versions are not installed by Package Control. This has to be enabled in its settings before attempting to install your package. I suggest releasing an non-prerelease version.
```

```md
The tests don't pass: https://packagecontrol.io/docs/submitting_a_package#Step_7
```

```md
Please follow the steps at the [Creating a Linter Plugin](http://sublimelinter.readthedocs.org/en/latest/creating_a_linter.html#preparing-for-publication) section of the SublimeLinter docs for creating a linter package.
They should not be added to this repository.
```

```md
By convention, your package is providing "completions" and not "auto-completions", because those would be context-aware (e.g. local variables and/or type awareness). Please adjust the label.
```
