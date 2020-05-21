

### Workflow

Reference: https://www.atlassian.com/git/tutorials/comparing-workflows

1. Get the most updated code

```shell
$ git clone git@github.com:SZ559/Well-Trajectory-Visualization-GUI-.git
```

2. Create your branch for development (ex: new "dev" branch)

```shell
$ cd Well-Trajectory-Visualization-GUI-
$ git checkout -b dev
```

3. Add new features, fix bugs, or do whatever you want in your branch, and commit

```shell
$ git add .
$ git commit -m "your commit message"
```

4. Before pushing your updates to remote, pull the most updated "master" branch and merge to your "dev" branch.
Resolve the conflicts if possible.

```shell
$ git pull --rebase origin master

## resolve conflicts... and commit
$ git add <changed-files>
$ git rebase --continue

$ git push -u origin dev
```

5. Open a new pull request to ask for merging your updates to "master" branch.
Remember that if the pull request is merged, your remote "dev" branch will also be deleted.

6. When updates are merged, change local branch to "master", pull new updates and checkout new development branch from the updated "master" branch.

```
git checkout master
git pull
git branch -d dev
git checkout -b dev
```

7. Repeat steps 3-6.

### Drawing Tab Page

#### Tab Header

`sizeOfCloseIcon = tab.Height - 2 * verticalPaddingForCloseIcon`
`tabHeaderName.Width = tab.Width - leftPadding - middleMargin - rightPadding - sizeOfCloseIcon`
`tabHeaderName.Height = tab.Height - 2 * verticalPaddingForHeaderName`

#### View Panel

To calculate the scaling factor of trajectory, imagine using the smallest cuboid (`cubT`) to hold the trajectory in 3D space.
The three panels also form as a cuboid (`cubP`) with same length and width. 
And then calculate the scaling factor by shrinking or magnifying `cubT` as much as possible to be fitly holed up by `cubP`.

In our case, 
