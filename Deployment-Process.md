Current Version: [JHU Libraries Atlassian / wiki / Development Workflow](https://jhulibraries.atlassian.net/wiki/spaces/IDC/pages/1817837595/Development+Workflow)

Using the [DRCC dev to LAG maintenance: Documentation round up](https://docs.google.com/document/d/1hOvKklBPRE7yPs2cWVry2qhr4iejD1Hz3On79EQ7zn8) and discussions from a OPs/Application developer meeting.

Changes are promoted: **Dev** → [Test](https://test.digital.library.jhu.edu) → [Stage](https://stage.digital.library.jhu.edu) → [Prod](https://digital.library.jhu.edu) & [Sandbox](https://sandbox.digital.library.jhu.edu)

1. Merge in dependency repos' pull requests ([idc-ui-theme](https://github.com/jhu-idc/idc-ui-theme), ...)
1. Merge in any [idc-isle-dc](https://github.com/jhu-idc/idc-isle-dc/pulls) pending pull requests needed for the release.
1. Create a tag using the [Semantic Versioning](https://semver.org) starting with "v."
1. Draft a release with the same name as the version.
1. [Create an OPs ticket](https://jhulibraries.atlassian.net/secure/CreateIssue.jspa?issuetype=3&pid=10500) to deploy the release.
1. Follow up with a comment in the [#idc](https://jhulibraries.slack.com/messages/idc/details) channel

Once deployment is complete 
Logs are exported to [Greylog](https://graylog.idc-kubernetes.cloud.library.jhu.edu:9000)