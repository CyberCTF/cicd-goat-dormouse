## Your accounts

| Service | Where | Username | Password | What you can do |
| --- | --- | --- | --- | --- |
| Gitea | `gitea` machine, web port | `alice` | `alice` | Write to `Cov/reportcov` (push commits); read `Wonderland/dormouse` |

`alice` is a Gitea account only: it doesn't exist in Jenkins (the `jenkins` machine). The
artifact server (the `prod` machine) serves `reportcov.sh` over HTTP and takes SSH logins as
`root` with a key only; you don't start with that key. The machines' addresses, including
`prod`'s SSH port, are on the lab page once the lab is running.

Clone the coverage tool with your Gitea account:

```
git clone http://alice:alice@<gitea address>/Cov/reportcov.git
```
