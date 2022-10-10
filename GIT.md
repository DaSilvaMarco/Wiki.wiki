## Base

Create and move to new branch.
```bash
git checkout -b "GET-${XXX}-${NAME}"
```

Watch modified files.
```bash
git status
```

See wich code is modified specificly (like in VS Code).
```bash
git diff
```

Add all modified files to index of the commit.
```bash
git add . OR git add ${NAME}
```

Push the index in the commit (-m for non interactive commit).
```bash
git commit -m "[GET-${XXX}-${NAME}]"
```

Push the commit to the distant repository. (-f or --force-with-lease)
```bash
git push
```

Watch all the commits.
```bash
git log
```

## Rebase
Update the branch with main
```bash
git checkout ${MAIN}
git pull
git checkout ${BRANCH}
git pull origin ${MAIN}
```

Merge various commits.
You have to pick the first one and fixup or squash with all others.
```bash
git rebase -i HEAD~${NUMBER_OF_COMMITS}
```

Abort the rebase.
```bash
git rebase --abort
```

```bash
git pull --rebase origin develop
```

## Stash

Options for git stash
```bash
git stash --help
```

Copy the changes.
```bash
git stash
```

Paste the changes and delete from stash
```bash
git stash pop
```

Watch the list of stash
```bash
git stash list
```
## Reset

Reset the branch (before commit).
```bash
git checkout . OR git restore --staged OR git reset --hard
```


Reset a x commits (after commit).
```bash
git reset --hard HEAD~x
```
Reset a local branch to a distant branch.
```bash
git reset --hard branch
```

## Amend

Remove a file or a repo to a commit
```bash
git rm FILE OR REPO -r
```

Modify a commit without committing another one
```bash
git commit --amend --no-edit
```





