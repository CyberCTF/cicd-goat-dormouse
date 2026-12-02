## Your accounts

| Service | Username | Password |
| --- | --- | --- |
| Gitea | `alice` | `alice` |
| Jenkins | `alice` | `alice` |

`alice` has write on `Cov/reportcov` and read on `Wonderland/dormouse` in Gitea. The artifact server
(`prod`) takes SSH as `root` by key only, and you don't start with that key. The machines' addresses
(`gitea`, `jenkins`, `prod`, including `prod`'s SSH port) are on the lab page once it's running.

Clone the coverage tool with your Gitea account:

```
git clone http://alice:alice@<gitea address>/Cov/reportcov.git
```
