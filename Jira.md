# FarmLab Jira


This document describes the style used for managing jira in any FarmLab Repository.

We'll definitely be tweaking and amending this over time, so let's consider it a living document. :)


### Descriptions

[](#description) Each description should explain the full feature with all its `special` stuff that must happen.

###### Right:

```markdown
As a user I want to be able to move a camera

As it would be impractical to use a camera for each plant.
As single camera will be used for each row.
To make sure that it is able to see every plant it has to be able to move above the plants on a rail, or similar.
```

###### Wrong:

```markdown
As a user I want to be able to move a camera

A camera should move to detect each plant
```
#### Github
[](#github) An issue on github should be created for each jira issue (follow the issue guidelines)

#### Merging
[](#merging) When merging a feature on github the corresponding issue MUST be closed.

#### Information
[](#information) Each issue should have an Estimate, Priority, Description, Assignee, Status and an Epic Link.

#### Epic
[](#epic) Each epic must follow the rules of an issue and have at least 3 issues inside of it.
