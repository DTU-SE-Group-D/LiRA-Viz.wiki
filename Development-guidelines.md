# Actions (pipelines)

Actions run tasks to ensure the quality of the code.

Here is the workflow to build and test the frontend and the backend
```mermaid
flowchart TD

    subgraph frontend
        dep[Install dependencies] --> prettier[Run prettier]
        -->Build[Build the frontend]
        -->tests[Run the tests]
    end

    subgraph backend
        bdep[Install dependencies] --> bprettier[Run prettier]
        -->bBuild[Build the frontend]
        -->btests[Run the tests]
        -->btestsee[Run the end-to-end tests]
    end
```

And the following workflow is for the documentation
```mermaid
flowchart LR

    subgraph frontend[Build frontend documentation]
        dep[Install dependencies] --> build[Build documenation]
        -->permissions[Fix files permissions]
        -->save[Save files as an artifact]
    end

    subgraph backend[Build backend documentation]
        bdep[Install dependencies] --> bbuild[Build documenation]
        -->bpermissions[Fix files permissions]
        -->bsave[Save files as an artifact]
    end

    frontend --> aggregate
    backend --> aggregate

    subgraph aggregate[Aggregate documentation]
        download[Download artifacts]
        --> checkout[Download the doc-builder repo]
        --> order[Reorder files]
        --> fsave[Save files as an artifact named github-pages]
    end

    aggregate -->|if push is on dev branch| deploy

    subgraph deploy[Deploy documentation]
        pages[Deploy github-pages artifact to GitHub Pages]
    end
```


# Prettier & ESLint

In order to keep a clean and coherent way of formatting files, Prettier and ESlint have been added to the development dependencies, be sure to run them from time to time. On Visual Studio Code, you can activate Prettier when you save a file by following [this tutorial](https://www.alphr.com/use-prettier-vs-code/).

# Branch usage

The two default branches are master and dev as follows:

```mermaid
%%{init: {'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit id: "0"
    commit id: "1"
    branch dev
    checkout dev
    commit id: "2"
    commit id: "3"
    branch awesome-feature
    checkout awesome-feature
    commit id: "4"
```

When a new feature is needed (or a fix for a bug), create a new branch (with an as explicit as possible name) and don't forget to create a pull request and add reviewers:

```mermaid
%%{init: {'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit id: "0"
    commit id: "1"
    branch dev
    checkout dev
    commit id: "2"
    commit id: "3"
    branch awesome-feature
    checkout awesome-feature
    commit id: "4"
    checkout dev
    commit id: "5"
    checkout awesome-feature
    commit id: "6"
```

When everything is done, reviewed, and the CI is successful, ask GitHub to merge in `dev` via the pull request*:

```mermaid
%%{init: {'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit id: "0"
    commit id: "1"
    branch dev
    checkout dev
    commit id: "2"
    commit id: "3"
    commit id: "5"
    commit id: "4"
    commit id: "6"
```

_*GitHub will actually rebase (put your branch on top of dev) and merge to keep the git history linear._

# Unit testing: Jest

To prevent breaking things when adding or modifying new features, we can add unit tests. The goal of these tests is to verify that a specific part (functions, components, API endpoints...) of the software is working as it supposes to work. I can be tricky, especially for the frontend to implement tests, but in the end it's really helpful to catch bugs before they have a large impact and to reduce debug time.

Jest is a package that allows devs to create tests. Usually, it will consist of a first part where the environment is created, then a call to the functionalities being tested and finally a verification of the outputs/actions of these functionalities.

Here are some examples of what can be done with React.js: [Default example with React.js](https://github.com/DTU-SE-Group-D/LiRA-Viz/blob/dev/frontend/src/Components/Navbar.test.tsx), [Jest documentation on snapshot testing](https://jestjs.io/docs/tutorial-react#snapshot-testing) and [Jest documentation DOM testing](https://jestjs.io/docs/tutorial-react#dom-testing)

Here are some examples for the backend: [Default example with NestJS](https://github.com/DTU-SE-Group-D/LiRA-Viz/blob/master/backend/test/app.e2e-spec.ts), [NestJS tutorial](https://docs.nestjs.com/fundamentals/testing) (skip installation part)

# Connect to the production server without password (setup ssh keys)

* On your machine, create ssh keys using `ssh-keygen -t ed25519`. You'll be asked a path to save the key, either leave it as it is or change it if you already have a key at the default path (to list your keys, on Linux/macOS do `ls ~/.ssh`, on Windows `dir c:\\Users\\[your username]\\.ssh`). Leave the passphrase empty _(be aware that it means that anyone having access to this file could just copy it to use it)_.
* Edit (and create if necessary) the `config` file in the `.ssh` folder in your user folder (on Linux/macOS in the `/home/[username]` folder, on Windows in the `c:\\Users\[username]`). In this file, add the following lines:
```
Host compute.dtu
        Hostname se2-d.compute.dtu.dk
        User [Your DTU username, for instance: s232496]
        IdentityFile [The path to the file create ealier, for instance: ~/.ssh/id_ed25519]
```
* Finally, send the public key to the server using `ssh-copy-id -i [path of the file with .pub at the end, for instance: ~/.ssh/id_ed25519.pub] [DTU username]@se2-d.compute.dtu.dk`. **Mind the .pub at the end**.
* Now, you can log into the server just by typing `ssh compute.dtu`!
