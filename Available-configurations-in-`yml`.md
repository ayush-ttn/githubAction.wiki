The `yml` file that is added in the .github/workflows path is responsible for the workflow. The `yml` file has the following components:
* `name` of the workflow is set at the first line
* `Event` that start the the workflow
* `Job`(s) that decide the VM and contains all the actions to be executed
* `Action`(s) that do the required setup or run commands

## Let's dive deeper into these components
A detailed explanation can be found on the [GitHub Documentation](http://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions) of the syntax. This is just a brief explanation of the workflow steps.

### Name
The name of the workflow that is shown on the Actions tab in GitHub. As there can be multiple workflow for a repo, the name is needed to show them in the list.
```yml
name: Build and upload the build on App Store
```

### Event/Triggers
The event determines when the workflow will be triggered and the jobs start. The trigger can also be a chron job.
```yml
on:
  push:
    branches:
       - main
    tags:
       - "v*"
  pull_request:
    branches:
       - main
```

### Job
A job contains the steps for a particular workflow e.g. checkout the code, building and generating a framework file. There can be multiple jobs in a workflow to have separate responsibilities e.g. one Job with steps to build and generate the package or the binary of and app and other job to upload and verify that package. The job also defines the VM needed for the steps.
```yml
jobs:
  CheckOut and build the app:
     runs-on: macos-latest #ubuntu-latest or windows-latest
     steps:
       - name: Checkout repo
       - uses: actions/checkout@v4

       - name: Build and archive project
       - run: ./build_project.sh # Script to build the project, in case of iOS, xcodebuild command and its parameters based on the type of project

       - name: Upload the archive to artifacts # Shown as the output of the workflow and the files can be downloaded as zip later
       - uses: actions/upload-artifact@v4
       - with:
           name: MyApp.xcarchive
           path: MyApp.xcarchive
```

### Action
The actions are the actual task that are performed in a workflow. An action can:
* Run a shell script
* Use pre-build Github Actions
* Call external script
```yml
steps:
  - name: Checkout repo
  - uses: actions/checkout@v4

  - name: Select XCode version
  - uses: mobiledevops/xcode-select-version-action@v1 #pre-build action https://github.com/marketplace/actions/xcode-select-version
  - with
      xcode-select-version: 16.1

  - name: Build the app with script
  - run: ./build.sh
```
The pre-built actions can be found on [this page](https://github.com/marketplace?type=actions).