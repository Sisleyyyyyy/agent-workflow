# Private project workflow

Follow [the workspace instructions](AGENTS.md) when publishing code and documenting changes.
For each new local project under Sisleyyyyyy, run these commands in its Git directory using PowerShell.

```powershell
git config --local user.name Sisleyyyyyy
git config --local user.email 373294575+Sisleyyyyyy@users.noreply.github.com
git config --local credential.https://github.com.helper ""
git config --local --add credential.https://github.com.helper "!gh auth git-credential"
```

Use a separate private repository per project. Verify the authenticated owner and private visibility before uploading. Keep access tokens in the operating system credential store.
