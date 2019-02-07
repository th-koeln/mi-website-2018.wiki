## Git Subtree Links
- https://artemis.atlassian.net/wiki/spaces/PD/pages/41648134/git+subtrees
- https://www.youtube.com/watch?v=t3Qhon7burE

## Git Subtree Commands

### Add Remote for subtree
git remote add -f mi-2017-module git@github.com:th-koeln/mi-2017.git

### Add Subtree itself
git subtree add --prefix=mi-moduls-po4/ mi-2017-module master

### Pull Changes from Subtree Master
git subtree pull --prefix=mi-moduls-po4/ mi-2017-module master