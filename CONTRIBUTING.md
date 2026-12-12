# Contributing to zaentrum

This guide holds for every repository of the zaentrum organisation: how a
change is proposed, how work that is in hand is shown, what a pull request has
to pass, and what never belongs in a public repository. It holds for a person
and for an agent alike. A security hole is not reported here: the
[security policy](https://github.com/zaentrum/.github/blob/main/SECURITY.md)
says how.

## The specification first

For anything a person sees, the specification comes first, then the code.
Every difference between what is built and the target is a numbered change in
a chapter of the [specification](https://github.com/zaentrum/zaentrum/tree/main/spec),
such as `11.C30`, with a status: proposed, approved, built, verified or
withdrawn. Only an approved change is built.

To propose a change, open a pull request to
[zaentrum/zaentrum](https://github.com/zaentrum/zaentrum) that adds it to its
chapter's Changes table as `proposed`. The owner approves it, or doesn't.
[Building from the specification](https://github.com/zaentrum/zaentrum/blob/main/AGENTS.md)
says what may be built, what a change asks for, and when it is done.

Work nobody sees, such as a test or a build step, goes straight to a pull
request in its repository.

## Taking an issue

The [board](https://github.com/orgs/zaentrum/projects/1) shows what is in hand,
so that nobody starts what someone else is on.

- Before you start an issue, or the story of a numbered change, look at its
  status. One that is **In Progress** is someone's: leave it, or ask.
- When you start, set it to **In Progress** on the board and assign it to
  yourself.
- When you give it up, set it back to **Todo** and take your name off, with a
  line in the issue on why.
- A maintainer sets **Done** at the merge.
- What you find on the way and didn't come for is a new issue, not a fix on
  the side.

## One change, one pull request

- Work on a branch, never on the main branch. Each change is one branch and one
  pull request, named by the change's number where it has one.
- A change to what the code does comes with a test that fails without it, with
  the change's number in its name. Say in the pull request how you saw it
  fail.
- A test checks what the code does. It doesn't look for words in the source,
  and it waits for what it checks, never for a fixed time.
- A pull request for an issue says `Fixes #N`. One for a numbered change names
  the change's story in full, without a closing word: the story closes when
  every app the change names has it.
- Keep a pull request small. Where one needs another, stack it on that one's
  branch. The main branches take fast-forward merges only, so a branch is
  rebased onto main before it merges.
- How a repository is built and tested is in the file `AGENTS.md` at its root:
  what it is, the command that builds it, the command that runs its tests, how
  it runs against the reference demo or recorded answers, and what its tests
  leave unchecked.

## The same in every app

chino looks and behaves the same on the web, on a phone and on both TVs.

- A change is built in every app its row names, close together, never in one
  alone.
- Inside one app, what an addon adds looks exactly like the app's own part of
  that kind: a card like the library's card, a page's heading like the app's.
- A pull request that changes a screen shows it: a picture of each state,
  beside the specification's figure and the other apps', with what still
  differs.

## What a pull request has to pass

- The repository's workflow, which builds it and runs its tests on every pull
  request. Two repositories differ:
  - zaentrum/zaentrum's one pull-request workflow, `docs-check.yml`, runs only
    when a pull request touches `docs/`, `spec/` or `scripts/`. Its `check` job
    runs `python3 scripts/check-docs.py`, `python3 scripts/check-spec.py` and
    `python3 scripts/capabilities.py --check`, and its `site` job builds the
    site from the pull request's `docs/` and `spec/`.
  - zaentrum/.github, this repository, builds nothing. Its one workflow,
    `neutrality.yml`, runs the neutrality check's own tests and then the
    check over this repository. Any other repository can call it from its
    own workflow.
- A review, and then a maintainer merges it. Anything that is not small is
  read by someone who did not write it. What a review finds beyond the pull
  request becomes an issue.

## What zaentrum is not

zaentrum catalogs and streams a library that is already on disk. Anything that
fetches or downloads content, decides what to go and get, or reaches out to
indexers or trackers lives outside these repositories, as an addon
([scope](https://github.com/zaentrum/zaentrum/blob/main/docs/architecture.md)).
A pull request that adds it is declined.

zaentrum is neutral: it holds no server, identity provider or branding of any
one installation. The platform learns its host and its identity provider from
its `Zaentrum` resource; the apps learn theirs from the server they are given.

## What never belongs in a public repository

Not in the code, a test, a commit message, an issue, a pull request, a page or
a picture:

- a hostname, an address, a path or a name of a real installation;
- the name of a private person, or an e-mail address: commit under the private
  address GitHub gives you;
- a password, a token, a key, a keystore or a kubeconfig;
- the name of another media product;
- the title of a real commercial film or show. The reference demo's
  open-licensed titles are fine.

And no sentence on a screen that is not true on every installation.

## Licence

What you contribute to a repository that has a `LICENSE` file is released under
the licence in it.
