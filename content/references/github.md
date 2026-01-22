---
draft: true

title: GitHub
---

# Repository Setup

Instructions to setup a newly created repository.

## License

Licenses I generally use are The Unlicense, Creative Commons license, and reserving all rights.

The Unlicense can be added by GitHub when creating a new respository. This is what to use for most 
code that I don't mind sharing.

I use Creative Commons licenses for projects that are writing, art, or other creative focused things. Not for code. 
If at all possible, split code and creative parts into separate repositories when a project needs both.

Manually add the following to the LICENSE file and change contents in `<>` to use a Creative Commons license:

```
[<Repo name>](<Repo link>)
© 2026 by [Michael Taylor](https://github.com/ElephantInTheRoom-Michael)
is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
```

For things like apps and games, or anything that doesn't have sharing value can be just copyrighted:

```
All Rights Reserved

Copyright © 2026 by Michael Taylor
```

## Development Flow Setup

### Labels

Labels should be added to issues when appropriate. Use all of the default GitHub labels. In addition, add
the following label names, descriptions, and colors:

- bite size (Issues expected to take about 1-2 hours to complete) #73c92b

### Pull Requests

In repository general settings turn off `Allow merge commits` and `Allow rebase merging`. This should leave `Allow
squash merging` as the only merging option.

Turn on `Always suggest updating pull request branches`.

Turn on `Automatically delete head branches`

### Main Branch Rules

Create a new ruleset named "Main". Set enforcement status to active. Add the default branch.

Turn on the following rules:

- Require linear history
- Require signed commits

For most projects these rules should also be on:

- Require a pull request before merging
- Require status checks to pass
