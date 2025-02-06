###  GitHub Actions work based on triggers(event), such as a Merge or push. These triggers can be further tuned to be specific to an event, such as pushing on the `main` branch only, merging a PR, pushing a new Tag for release, etc. 
The Workflow goes like following:
* An `event` is triggered e.g. Merging a PR to `main` branch
* The `event` starts a `job` that will execute on a specific Virtual Machine(VM) that is mentioned in the config
* An `event` can have multiple `job`
* The `job` contains steps(`actions`) that need to be executed on the VM
* The `action` can be anything from checking out the repo or creating a build to publishing the app on the store


Here is the overview of how the actions are set:
* Add a `yml` file in `.github/workflows` folder at the root of your repo
* In the `yml` add the trigger and the Phases with steps that the workflow needs to follow
