# FarmLab Commits


This document describes the style used for commits in any FarmLab Repository.

We'll definitely be tweaking and amending this over time, so let's consider it a living document. :)


### Commit Message

#### Layout
[](#layout) Each commit message must contain both a title and a description

###### Right:

```markdown
Added partial partition table edits (title)

We can now alter an existing partition table.
If the table option on a disk model is set to false then a existing
partition table will be altered instead of writing a complete new
partitiontable.

Resizing of existing partitions in a partitiontable is now also possible
This is set on a per partition basis with the new resize option. If the
resize option is provided than you must also provide a size option
telling us the new size of your partitition.

A new optional argument is provided to the partitiontable. You can now
set the offset attribute on a partition. This offset it the partition
number in the partitiontable. By default we calculate it as the N-th
element of the array of partitions. But you can override that behaviour
by explicitly setting that option to a number
```

###### Wrong:

```markdown
Added partial partition table edits
```

```markdown
Added partial partition table edits

Added new options to a partitiontable object
```

#### PGP
[](#pgp) Each commit should be signed by a pgp key. Core team members don't need to but external users need to sign there keys
<br>
[GPG On Github](https://help.github.com/en/articles/generating-a-new-gpg-key)

#### Only function
[](#function) Each commit should only add one thing (functional thing). Eg add `file creation` or add new `parsable object` etc. No commit should contain something like this `Added parser and writer` The `and` is a dead giveaway that you are doing multiple things.
