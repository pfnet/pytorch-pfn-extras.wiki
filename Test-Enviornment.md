1. Create a pull-request that changes the test environment.
2. Trigger a build for the PR via https://ci.preferred.jp/pytorch-pfn-extras.prep-linux/ to use the updated image.
3. If you are adding a new FlexCI project, create a new project via [FlexCI](https://ci.preferred.jp/) and configure a [webhook](https://github.com/pfnet/pytorch-pfn-extras/settings/hooks) to trigger the project.
4. Trigger a test run via pull-request comment `/test`.
