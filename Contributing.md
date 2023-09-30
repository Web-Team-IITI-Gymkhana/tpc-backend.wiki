## How to contribute

### Contributing to TPC Portal

#### Prerequisites

In order to download necessary tools, clone the repository, and install dependencies via yarn, you need network access.

You'll need the following tools:

[Git](https://git-scm.com/)
[Node.JS](https://nodejs.org/en/), x64, version >=18.15.x and <19
[Yarn 1](https://classic.yarnpkg.com/en/), version >=1.10.1 and <2, follow the [installation guide](https://classic.yarnpkg.com/en/docs/install)

#### Enable Commit Signing
Follow the [Commit Signing](https://github.com/microsoft/vscode/wiki/Commit-Signing) guide.

#### Build and Run

##### Getting the sources
First, fork the TPC backend repository so that you can make a pull request. Then, clone your fork locally:

```
git clone https://github.com/<<<your-github-account>>>/tpc-backend.git
```
Occasionally you will want to merge changes in the upstream repository (the official code repo) with your fork.

```
cd tpc-backend
git checkout main
git pull https://github.com/Web-Team-IITI-Gymkhana/tpc-backend.git main
```
Manage any merge conflicts, commit them, and then push them to your fork.

Note: The `tpc-backend` repository contains a collection of GitHub Actions that help us with triaging issues. As you probably don't want these running on your fork, you can disable Actions for your fork via `https://github.com/<<Your Username>>/tpc-backend/settings/actions`.

##### Build
Install and build all of the dependencies using Yarn:

```
cd tpc-backend
yarn
```