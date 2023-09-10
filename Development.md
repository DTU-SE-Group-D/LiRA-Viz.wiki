# How to?
## Start the backend server

```bash
cd backend/
npm i # install node modules
npm run start # start the backend
```

## Start the frontend server

```bash
cd frontend/
npm i # install node modules
npm run start # start the backend
```

# Prettier & ESLint

In order to keep a clean and coherent way of formatting files, Prettier and ESlint have been added to the development dependencies, be sure to run them from time to time. On Visual Studio Code, you can activate Prettier when you save a file by following [this tutorial](https://www.alphr.com/use-prettier-vs-code/).

# Branch usage

The two default branches are master and dev as follows:

```mermaid
%%{init: {'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit
    commit
    branch dev
    checkout dev
    commit
    commit
    branch awesome-feature
    checkout awesome-feature
    commit
```

When a new feature is needed (or a fix for a bug), create a new branch (with an as explicit as possible name) and don't forget to create a pull request and add reviewers:

```mermaid
%%{init: {'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit
    commit
    branch dev
    checkout dev
    commit
    commit
    branch awesome-feature
    checkout awesome-feature
    commit
    checkout dev
    commit
    checkout awesome-feature
    commit
```

When everything is done, reviewed, and the CI is successful, merge in `dev`:

```mermaid
%%{init: {'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit
    commit
    branch dev
    checkout dev
    commit
    commit
    branch awesome-feature
    checkout awesome-feature
    commit
    checkout dev
    commit
    checkout awesome-feature
    commit
    checkout dev
    merge awesome-feature
```
# Unit testing: Jest

To prevent breaking things when adding or modifying new features, we can add unit tests. The goal of these tests is to verify that a specific part (functions, components, API endpoints...) of the software is working as it supposes to work. I can be tricky, especially for the frontend to implement tests, but in the end it's really helpful to catch bugs before they have a large impact and to reduce debug time.

Jest is a package that allows devs to create tests. Usually, it will consist of a first part where the environment is created, then a call to the functionalities being tested and finally a verification of the outputs/actions of these functionalities.

Here are some examples of what can be done with React.js: [Default example with React.js](https://github.com/DTU-SE-Group-D/LiRA-Viz/blob/master/frontend/src/App.test.tsx), [Jest documentation on snapshot testing](https://jestjs.io/docs/tutorial-react#snapshot-testing) and [Jest documentation DOM testing](https://jestjs.io/docs/tutorial-react#dom-testing)

Here are some examples for the backend: [Default example with NestJS](https://github.com/DTU-SE-Group-D/LiRA-Viz/blob/master/backend/test/app.e2e-spec.ts), [NestJS tutorial](https://docs.nestjs.com/fundamentals/testing) (skip installation part)


 