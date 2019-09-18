# FarmLab Issues


This document describes the style used for issues in any FarmLab Repository.

We'll definitely be tweaking and amending this over time, so let's consider it a living document. :)


### Markdown

[](#general) Each issue should follow the markdown rules.

[](#title) If the issue is a user story from jira use the `[FEATURE] jira-number-description` syntax. Where `jira-number` is the number of the jira story and `description` is a one/two word description

###### Right:

```markdown
[FEATURE] 40-mqtt
```

###### Wrong:

```markdown
40
feature 40
feature 40-mqtt
40-mqtt
[feature] 40-mqtt
```

[](#title) If the issue is about something else use the `[issue] description`syntax. Where `issue` is the type of issue (in capital letters) and `description` is a one/two word description

###### Right:

```markdown
[BUG] i2c sync
[REFACTOR] db connection
```

###### Wrong:

```markdown
bug i2c sync
i2c-sync
refactor db connection
[refactor] db connection
refactor-db connection
```


[](#description) If the issue is from jira. Then copy past that user stories description here. Otherwise fill in the most appropriate issue template. Example templates can be found in this repository.

### labels

[](#labels) Each issue must be marked with labels so we know what type of issue we are dealing with
eg `BUG` or `FEATURE` or `EPIC`


### examples

[](#code) If possible give small code examples on how to potentially implement said feature/bug/refactor