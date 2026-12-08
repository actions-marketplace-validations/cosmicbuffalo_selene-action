# selene-action

Installs [selene](https://github.com/Kampfkarren/selene), the Lua linter, and runs it.
A drop-in replacement for the removed `NTBBloodbath/selene-action`, with the same inputs.

```yaml
- uses: cosmicbuffalo/selene-action@v1.0.0
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    version: latest # or a release such as 0.33.0
    args: --display-style=quiet lua/
```

| Input     | Required | Description                                                    |
| --------- | -------- | -------------------------------------------------------------- |
| `token`   | yes      | GitHub token, used to download selene releases                 |
| `args`    | yes      | Arguments passed to selene, split on whitespace                |
| `version` | no       | selene release to use, or `latest` (the default)               |

Works on Linux, macOS and Windows runners. Selene is added to `PATH`, so later steps can run it too.
