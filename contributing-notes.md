This workflow assumes that you are comfortable working with Python, git, github, and conda and mamba in conda environments. 

If any of the following is unfamiliar or unclear, please [post an issue](https://github.com/kutaslab/fitgrid/issues/new) with your question/suggestion. 

**Development overview: stable and pre-releases**

* fitgrid is semantically versioned Major.miNor.Patch (M.N.P).

* The kutaslab/fitgrid/main branch = the latest stable release tagged vM.N.P

* The kutaslab/fitgrid/dev branch = the pre-release for the next stable release, versioned M.N.P+1.devX

* Contributions are incorporated into pre-releases.

If you have a suggestion for contribution or please post 
As a contributor you should first fork this github repo (one-time) and then contact maintainers (always) sync your dev branch with kutaslab/fitgrid/dev and create a new working branch off the latest commit on kutaslab/fitgrid/dev.

When your new work is done, including new pytests in tests/test_*.py to cover any new functionality, and the [continuous integration github Action](https://github.com/kutaslab/fitgrid/actions) is passing in your fork repo, you make a pull request (PR) back to kutaslab/fitgrid/dev for review.

When the contribution is accepted, maintainers bump the development version from M.N.P.devX to M.N.P.devX+1 and merge the PR into kutaslab/fitgrid/dev branch which triggers the M.N.P.devX+1 pre-release conda package upload on anaconda.org.

Voila, the contribution is conda packaged for testing as a pre-release in the wild and (if all goes well) will be part of the next stable release.

**Developing in a conda environment**

**Since fitgrid is wholly dependent on conda packaging, you should write and test your code in an active conda environment populated with fresh fitgrid-compatible conda packages because that's what the continuous integration does** Minor tweaks and docs edits can get by without this.


**Contributing**

* Always create working branches for new work from the latest commit on kutaslab/fitgrid/dev.
* Never commit your work directly to main or dev branch or it may be lost.


One-time setup

* On github, fork kutaslab/github/fitgrid on github as userid/fitgrid.
* On your local machine, clone your userid/fitgrid fork.

Starting new work

* Create a new conda development environment (more on this below) by installing the latest fitgrid from kutaslab/label/pre-release on anaconda.org
* Activate the conda environment and then pip install your local repo fitgrid in [editable ("develop") mode](https://pip.pypa.io/en/stable/cli/pip_install/#editable-installs).
* Make sure your local fitgrid/dev branch is up to date with kutaslab/fitgrid/dev (since you should never commit to
* Create a local working branch.

Develop-test-cycle on your local working branch.

* Make and debug your changes on the working branch. If you add new functionality, add pytests that cover them in tests/test_*.py.
* Ensure all pytests and the black code format check passes in the conda development environment (because the Action CI checks this too).
* Push your working branch to your forked fitgrid github repo.
* Ensure the triggered fitgrid continuous integration github Action passes, if not repeat the debug-pytest-black-commit-push cycle until it does.

**Present your new work for review**

* Double check the working branch on your fork passes the fitgrid Action CI.
* Make a pull request (PR) from the working branch on your fork back to kutaslab/fitgrid/dev.


**How to creating a conda development environment for fitgrid**



  ```
  mamba create --name fg_compat fitgrid -c kutaslab/label/pre-release -c ejolly -c conda-forge --strict-channel-priority
  conda activate fg_compat
  pip install -e --no-deps .
  mamba install black pytest
  ```

  What just happened? The mamba create command installs the latest fitgrid pre-release conda package and the dependency solver populates the environment with its latest dependencies. The pip install -e wipes out the just-installed fitgrid package in the new environment and replaces it with a link to your local repo, so changes you make to the code are loaded when fitgrid modules are imported as you develop and run pytests. **This is the ONLY time you should use pip install in a conda environment when you are working with fitgrid.** The black and pytest packages are installed into the development environment so you can verify they pass locally before pushing to github where the continuous integration github Action will run these same checks.

* Update your local dev branch to and checkout a new working branch.

  ```
  git fetch origin dev
  git reset --hard FETCH_HEAD
  git checkout -b new_branch
  ```

  What just happened? The git fetch and reset ensures your local dev branch is current with the latest kutaslab/fitgrid/dev branch. The git checkout -b starts a new working branch from that point ... call the new branch something sensible, not new_branch. **Note: Always checkout and make changes on the new working branch. The dev branch commit history belongs to the kutaslab/fitgrid repo and the hard reset will wipe out any local commits.**


* Develop and test

  On the new working branch of your local fitgrid repo

    * Make and save your changes.
    * In the top-level directory run `black -S -l 79 .` to reformat the Python code.
    * In the top-level directory run `pytest`
    * Revise as needed and re-blacken until all the pytests pass.
    * Commit your local changes
    * Push your working branch to your fork with the -u option to set the upstream branch the first time and without it after that.
      
      ```git push -u origin new_branch```

      or 

      ```git push origin new_branch```
      


* Check the CI checks pass

  This is the not-fun part. 

        




Requirement
-----------

- a Linux (x86_64) or Mac (Intel) computer
- `git`
- `conda`

Recommended
-----------

- `mamba` for creating and installing conda packages more quickly than `conda`

Setup
-----

1. **Clone** the latest fitgrid **development** branch from github:

   ```bash
   git clone --branch dev --single-branch https://github.com/kutaslab/fitgrid.git/dev
   ```

2. **Checkout** a new working branch (but call it something sensible, not `new-branch`).

   ```bash
   git checkout -b new-branch
   ```

3. **Create and activate a conda development environment**, it may take a while to install all the latest fitgrid dependencies.
   If you don't have ``mamba`` available, replace it with ``conda`` in the following commands.

   ```bash
   mamba create -n fitgrid_compat -c kutaslab/label/pre-release -c defaults -c conda-forge -c ejolly -y
   mamba activate fitgrid_compat
   ```

   ```bash
   mamba create -n fitgrid_compat -c kutaslab/label/pre-release -c defaults -c conda-forge -c ejolly -y
   mamba activate fitgrid_compat
   ```

4. **Install** `fitgrid` in development mode so `import fitgrid` imports the changes you make to the source:

   ```bash
   pip install -e .
   ```

Making changes
--------------

1. If you are working on a new feature or fixing a bug, add tests that will pass when the feature is added or the bug is fixed.

2. Make your changes.

3. Run `pytest` regularly as you are iterating on your feature/bugfix.

4. `fitgrid` uses a code formatter called Black to enforce a uniform code style. Install it if you don't have it:

    ```bash
    conda install black
    ```
   We use the draconian convention of a maximum line length of 79, so run the following to format your code accordingly:
   ```bash
   black -S --line-length=79 .
   ```

   `-S` is there to allow both single quotes and double quotes for strings.

5. Make sure all tests pass and your code is formatted appropriately. You are almost ready to submit your changes. While you've been working on your branch, someone might have merged something into dev, so you need to ensure you are up-to-date:

   ```bash
   git checkout dev
   git pull
   git checkout - # switch back to your branch
   git rebase dev
   ```

7. Assuming the previous step didn't fail, you are now ready to submit your changes and push your branch to the repo:

   ```bash
   git push --set-upstream origin new-branch
   ```
   where `new-branch` is the name of your branch.

8. Check the Actions tab on https://github.com/kutaslab/fitgrid/actions and make sure your new branch is passing all the Actions tests.

8. If all Actions pass, use the the GitHub interface, and make a pull request to dev.