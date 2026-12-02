## Your accounts

| Service | Username | Password |
| --- | --- | --- |
| Gitea | `alice` | `alice` |
| Jenkins | — | — |

Each service has its own accounts: `alice` is a Gitea account (write on `Cov/reportcov`, read on
`Wonderland/dormouse`) and doesn't exist in Jenkins, which you don't start with. The artifact
server (`prod`) takes SSH as `root` by key only, and you don't start with that key. The machines'
addresses (`gitea`, `jenkins`, `prod`, including `prod`'s SSH port) are on the lab page once
it's running.

Clone the coverage tool with your Gitea account:

```
git clone http://alice:alice@<gitea address>/Cov/reportcov.git
```
