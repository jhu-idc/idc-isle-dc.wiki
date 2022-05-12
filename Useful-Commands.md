## Get changelog
```shell
git log development $(git describe --tags --abbrev=0)..HEAD --oneline
```