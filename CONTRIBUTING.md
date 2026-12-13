# Contributing to RIOT
[contributing]: #contributing

Welcome to RIOT's contributor guide! This document will guide you through the
process of contributing to RIOT.

First of all, thanks a lot for taking the time to contribute to RIOT! We are
always happy to see new contributors and will do our best to help you getting
your contributions integrated.

Please make sure you read and adhere to our [Code of Conduct][code-of-conduct].

RIOT is an open-source project and welcomes contributions from anyone.
Contributions can come in various shapes:

- [Reporting bugs][bug-reports-and-feature-requests]
- [Suggesting features][bug-reports-and-feature-requests]
- [Contributing code][contributing-code]
- [Writing Documentation][writing-documentation]

[code-of-conduct]: https://guide.riot-os.org/general/code_of_conduct/

## Getting Started

If you are new to RIOT, we recommend to start by reading the
[Getting Started][getting-started] guide. It will guide you through the process
of setting up your development environment and building your first RIOT
application.

[getting-started]: https://guide.riot-os.org/getting_started/

## Bug reports and feature requests
[bug-reports-and-feature-requests]: #bug-reports-and-feature-requests

For bug reports and feature requests, please use the [RIOT issue tracker][riot-issues]
on GitHub.

When reporting a bug, please make sure to provide as much information as
possible, including:

- A clear and descriptive title
- The version of RIOT you are using (or the commit hash if you are running on
  master)
- The hardware and OS you are using (including the board, CPU, toolchain, etc.)
- A step-by-step description of how to reproduce the issue
- The expected behavior and what actually happened
- Any relevant logs or error messages

For feature requests, please provide a clear and concise description of the
feature you would like to see, why it would be useful, and any relevant context
or background information.

Before opening a new issue, please search the issue tracker to see if the issue
or feature has already been reported or requested.

***Note:*** If you suspect a security vulnerability, please do **NOT** open an
issue on the issue tracker. Instead, please report it via our responsible disclosure
process by sending an email to [security@riot-os.org][email-security]. We will
then work with you to resolve the issue confidentially. The security team will
handle the report with high priority and keep you informed about the progress.
We kindly ask you to give us a grace period of up to 6 months to fix the issue
before disclosing it publicly.

[riot-issues]: https://github.com/RIOT-OS/RIOT/issues
[email-security]: mailto:security@riot-os.org

## Contributing code
[contributing-code]: #contributing-code

Contributions to RIOT are submitted via [GitHub Pull Requests][pull-requests].

To propose code changes to the main RIOT repository, follow this workflow:

1. **Fork and branch**: Fork the repository on GitHub and create a dedicated branch off `master` (see [Work on branches][work-on-branches]).
2. **Implement and format**: Write your code adhering to RIOT [Coding conventions][coding-conventions] (`make uncrustify-check`).
3. **Verify locally**: Build and run relevant tests and static checks (`make static-test`).
4. **Commit**: Format commit headers and messages according to [Commit conventions][commit-conventions].
5. **Open a PR**: Push your branch to GitHub and open a [Pull Request][pull-requests].
6. **Iterate on review**: Address reviewer feedback using `--fixup` commits (see [Working with Git][working with git]).
7. **Merge**: Once approved and squashed upon maintainer request, your PR will be merged into `master`.

Be sure to read the [general tips] below.
If you are using AI tools, please also read [our AI Policy][ai-policy].

[pull-requests]: https://github.com/RIOT-OS/RIOT/pulls
[general tips]: #general-tips
[ai-policy]: https://guide.riot-os.org/general/ai_policy/

### General Tips
[general-tips]: #general-tips

- Keep your changes small and focused. Smaller changes are easier to review and
  more likely to be accepted quickly.
- Follow our [Coding conventions][coding-conventions].
- Make sure your code compiles and passes all tests.
- Write tests for your changes.
- Document your code.
- Write meaningful commit messages. See [Commit conventions][commit-conventions].
- Be patient and responsive to review comments.

### Running tests (`native`)
[running-tests]: #running-tests

Before submitting a Pull Request, you should always test your changes locally.
The easiest way to test your changes is to run the tests on the `native` board.
The `native` board allows you to run RIOT as a standard user process on your
host computer (Linux, macOS, BSD).

To run the automated tests on `native`, execute the following command from the
root of the RIOT repository:

```shell
make -C tests/unittests test-native
```

To run a specific test application on `native`:

```shell
make -C tests/sys/shell/ all test
```

You should also run the static code checks to verify code style and detect
common issues:

```shell
make static-test
```

### Coding conventions
[coding-conventions]: #coding-conventions

RIOT has a set of coding conventions that all code must adhere to. The coding
conventions are documented in the [Coding conventions guide][coding-conventions-guide].

To automatically check and format your code according to the RIOT coding
conventions, you can use the `uncrustify` tool:

```shell
make uncrustify-check
```

To automatically format modified files:

```shell
make uncrustify
```

[coding-conventions-guide]: https://guide.riot-os.org/c_tutorials/coding_conventions/

### Commit conventions
[commit-conventions]: #commit-conventions

Commit messages should follow the standard RIOT format:

```text
<area of code>: <imperative summary of change>

<optional detailed description>
```

- `<area of code>` specifies the part of the codebase affected by the commit
  (e.g., `drivers/sx127x`, `sys/net`, `cpu/stm32`).
- The summary should be concise, written in the imperative mood ("add", "fix",
  "remove", not "added", "fixing", "removes"), and should not end with a period.
- Do not use no-merge keywords such as `fixup`, `squash`, or `DONOTMERGE` in
  final commit messages.

### Pull Requests
[pull-requests-workflow]: #pull-requests

When opening a Pull Request:

1. Base your branch on the upstream `master` branch.
2. Provide a clear and concise description of the changes introduced by the PR.
3. Link any related issues or discussions.
4. Ensure all CI tests pass.
5. Address feedback from reviewers in a timely manner.

## Writing Documentation
[writing-documentation]: #writing-documentation

Documentation improvements are always welcome and a good starting point for
new contributors. This kind of contribution is merged quite quickly in general.

RIOT documentation is built with [Doxygen][doxygen] and [Starlight][starlight].
Doxygen reads files in the RIOT source code to generate
the modules, CPUs, boards and packages API documentation.
Starlight is used to generate the guides and tutorials.

Refer to the [How to Doc guide][how-to-doc] for more information on how to write guides
and [coding conventions documentation][coding-conventions-documentation]
for more information on how to write code documentation.

[doxygen]: http://www.doxygen.nl/
[starlight]: https://starlight.astro.build/
[how-to-doc]: https://guide.riot-os.org/misc/how_to_doc/
[coding-conventions-documentation]: https://guide.riot-os.org/c_tutorials/coding_conventions/#documentation

## Working with Git
[working with git]: #working-with-git
Using git is a bit difficult for newcomers. If you are completely new to git,
we recommend that you [start by learning it][try-github-io] a bit. You can also
read the official [getting started documentation][git-scm-getting-started].

In this section, we give the bare minimum for a better experience with our
development workflow on GitHub.

[try-github-io]: https://try.github.io/
[git-scm-getting-started]: https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository

### Setup your local RIOT repository
[setup-your-local-riot-repository]: #setup-your-local-riot-repository

Before you start modifying code, you need to fork the RIOT upstream repository
from the [RIOT main GitHub page][riot-github].

If it's your first time with git, configure your name and emails:

```shell
git config --global user.name = "<your name here>"
git config --global user.email = "<your email address here>"
```

Then clone locally your fork of RIOT (replace `account name` with your actual
login on GitHub):

```shell
git clone git@github.com:<account name>/RIOT.git
```

You can keep any branch of your local repository up-to-date with the upstream
master branch with the following commands:

```shell
git checkout <branch name>
git pull --rebase https://github.com/RIOT-OS/RIOT.git
```

Use it before opening a PR. This will at least ensure the PR is mergeable but
also that it is up-to-date with the upstream repository.

[riot-github]: https://github.com/RIOT-OS/RIOT

### Work on branches
[work-on-branches]: #work-on-branches

Avoid opening a PR from the `master` branch of your fork to the master branch of
the RIOT upstream repository: update your master branch and start a new branch
from it.

```shell
git checkout master
git pull --rebase https://github.com/RIOT-OS/RIOT.git
git checkout -b <new branch>
```

You can then do your changes, commit them and push them to your local repository
by using the following command:

```shell
git push origin <your branch>
```

### Add fixup commits during review
[add-fixup-commits-during-review]: #add-fixup-commits-during-review

To keep the history of changes easier to track for reviewers, it is recommended
to push your review request updates in fixup commits.

Let's say your PR contains 3 commits with comments: `prefix1: change 1`,
`prefix2: change 2` and `prefix3: change 3`.

Instead of committing changes in `prefix2` in a 4th commit `prefix2: change 4`,
you can use the `--fixup` option:

```shell
git add /path/of/prefix2
git commit --fixup <prefix2 commit hash>
```

### Squash commits after review
[squash-commits-after-review]: #squash-commits-after-review

During the course of a Pull Request, a lot of `fixup!` commits can accumulate.
To keep the project commit history clean, these commits have to be combined
(squashed) into sensible commits. This is a good opportunity to take a look
again at again our [commit conventions].

***Note:*** The static tests will warn you about no-merge keywords such as
`fixup` or `DONOTMERGE`. These commits have to be squashed or removed before a
merge is permitted.

***Watch out:*** Don't squash your commits unless a maintainer asks you to do it.

Otherwise the history of review changes is lost and for large PRs, it
makes it difficult for the reviewer to follow them. It might also happen that
you introduce a regression and won't be able to recover your working state from
previous commits.

Squashing a commit is done using the `rebase` subcommand of git in interactive
mode, you can find information on rebasing in the
[GitHub rebase documentation][about-git-rebase].

[about-git-rebase]: https://help.github.com/articles/about-git-rebase/

The safest method to squash your commits is to find out the last commit hash
of the `master` branch with `git merge-base HEAD master`.

You can then execute `git rebase -i <last master hash>`, which will show you
all the commits you have made since in a text editor. You can select, drop,
reorder and squash the commits here.

If you used [fixup commits](#add-fixup-commits-during-review) during the review
phase, squashing commits can be performed in a single command:

```shell
git rebase -i --autosquash <last master hash>
```

If you encounter a merge conflict, it is generally easiest to use a merge tool
like [meld](https://meldmerge.org/) or the built-in merge tool of your editor
or IDE.

After the merge conflict is resolved you can continue the rebase by using

```shell
git rebase --continue
```

Once squashing is done, you will have to force push your branch to update the
PR:

```shell
git push origin <your branch> --force-with-lease
```

### Manually rebasing
[manually-rebasing]: #manually-rebasing

A maintainer might ask you to rebase your Pull Request for various
reasons. Sometimes the development on the `master` branch has progressed,
making a rebase in your Pull Request necessary to apply upstream changes.

First, you have to sync your fork to the upstream `master` branch.
You can do that by visiting your fork on https://github.com/username/RIOT.
You will find a message such as
`This branch is 4 commits behind RIOT-OS/RIOT:master.`. To the right of this
message there is a `Sync Fork` button that allows you to `Update Branch`.

Once the `master` branch of your fork has been updated, you can use
`git pull master` in your console to fetch the latest changes.

To perform the rebase, you have to be on your development branch, so if
necessary checkout to your branch and run `git rebase master`.

Ideally, no conflicts should arise. If that happens, take a look at the
previous section.

You then have to force push your updated branch to the remote repository by
using the following command:

```shell
git push origin <your branch> --force-with-lease
```

## Mediating Conflicts
[mediate-conflicts]: #mediate-conflicts

A diverse community such as the RIOT community has inherently a diverse set of
views and opinions. Occasionally those may clash, even with all parties adhering
to our [code of conduct][code-of-conduct]. In case you seek out help to resolve
it you may send an email to [mediator email list][email-mediator]. The email
will be forwarded to a panel of mediators consisting of trusted RIOT
community members including both maintainers and non-maintainers.

We see the mediation as a tool to solve conflicts, not as a way to sanction
people. Hence, do not be afraid to contact our mediators and equally do not
feel denounced or punished if someone invokes mediation.

This is a (non-exhaustive) list of reasons you can ask for mediation:

- You are a contributor and feel being treated unfairly by another contributor
  or maintainer
    - Your PR is rejected/blocked for unjust or non-technical reasons.
    - A PR is rejected/blocked for valid technical reasons, but without due
      consideration of your arguments
    - A maintainer is asking for disproportionate changes to your PR in order
      to get it upstream, e.g. fixing issues unrelated to your PR
- You disagree with other contributors/maintainers on how RIOT should evolve
    - E.g. there are competing pull requests that cover highly related use
      cases and there is a disagreement which should be preferred
    - A pull request results (or resulted) deliberately in a regression for a
      particular use case, e.g. by doing a different trade-off that benefits
      another use case
    - A feature relevant for your use case has been deprecated/removed
      (e.g. to reduce maintenance burden, reduce (perceived) duplication of
      features, etc.) but your use case relies on the feature or implementation
      details of the feature

Note: Violations of our [code of conduct][code-of-conduct] should be reported
      to [email-coc]. See our [code of conduct][code-of-conduct] for more
      details.

[code-of-conduct]: https://guide.riot-os.org/general/code_of_conduct/
[email-mediator]: mailto:mediation@riot-os.org
[email-coc]: mailto:conduct@riot-os.org

## Extractive Contributions
[extractive-contributions]: #extractive-contributions

Please be aware that we may close issues and pull requests
that we consider as [extractive contribution][guide-extractive-contributions].

[guide-extractive-contributions]: https://guides.riot-os.org/general/ai_policy/#extractive-contributions

If your contribution has been closed as extractive contribution, this does not mean
that you are not welcome to our community. If you are willing to invest time
and to learn, we are more than happy to guide and help you. A good first step to
show that you are willing to invest time is to follow [our guide][guide] to set
up your development system, so that you can compile and test your contributions.
A good second step would be to go [through our tutorials][tutorials] with little
to no help of an LLM. We are also happy to answer your questions about the
tutorials, if you get stuck.

[guide]: https://guide.riot-os.org/getting_started/
[tutorials]: https://github.com/riot-os/tutorials
