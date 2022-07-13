## Git

Create and move to new branch.
```bash
git checkout -b "GET-${XXX}-${NAME}"
```

Watch modified files.
```bash
git status
```

See wich code is modified specificly (likNe in VS Code).
```bash
git diff
```


Add all modified files to index of the commit.
```bash
git add .
```

Add a specific file to the index of the commit.
```bash
git add ${NAME}
```

Push the index in the commit (-m for non interactive commit).
```bash
git commit -m "[GET-${XXX}-${NAME}]"
```

Push the commit to the distant repository.
```bash
git push
```

Merge various commits.
You have to pick the first one and fixup or squash with all others.
```bash
git rebase -i HEAD~${NUMBER_OF_COMMITS}
```




