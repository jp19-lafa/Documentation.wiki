# FarmLab Pull Requests


This document describes the style used for pull requests in any FarmLab Repository.

We'll definitely be tweaking and amending this over time, so let's consider it a living document. :)


### Markdown

[](#general) Each pull request should follow the markdown rules.

[](#title) The title must reference a github issue followed by a short description. Start the description with a capital letter and divide the two by a `|`

###### Right:

```markdown
issue #34 | Added persistent storage on a node
```

###### Wrong:

```markdown
Added storage
issue #34 | added persistent storage on a node
issue #34 Added persistent storage on a node
```

[](#description) Tell us what you did and how you did it. Don't forget to give details on things we need to change on our environment such as a new dependency, extra commands to run etc

###### Right:

````markdown
Storage is now added on each client. All files are located in `~/.cache/farmlab/*`
Each file is a log of a separate sensor.

A new dependency has been added (PyYaml).
To install it simply run the following command on your raspberry pi
```bash
sudo pip install pyyaml # or in a virtual env
```
After that you can start the application as normal
````

###### Wrong:

````markdown
Storage is now added so we can survive if a network connection would fail
````


### labels

[](#labels) Each pull request must be marked with labels so we know what type of pull request we are dealing with
eg `BUG` or `FEATURE`


### review

[](#review) At least on of the FarmLab members must verify a pull request. If more people can review it that's a bonus.


### pgp

[](#pgp) pgp signing of a commit is required if you are not a core member. or if you do pull requests from a fork.


### checks

[](#checks) All checks from our ci pipeline must succeed before merging into master.

### Closing

[](#closing) When closing a pull request remove the branch the pull request was coming from