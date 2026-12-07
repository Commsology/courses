# IBM Cloud courses

Short, interactive courses on IBM Cloud that need no account or cluster. Each course runs in the
browser against a simulated console, and most have a narrated video version.

This is not an IBM product and IBM does not support it. It is the author's own work, written for
VMware, server and backup administrators. IBM Cloud, Red Hat and OpenShift are trademarks of their
owners.

## The courses

| Course | Folder |
|---|---|
| Learn IBM Cloud VPC without an account | `docs/vpc/` |
| Learn ROVS (Red Hat OpenShift Virtualization Service) without a cluster | `docs/rovs/` |
| Learn IBM Cloud Backup and Recovery without an account | `docs/backup/` |
| Learn IBM Cloud Cyber Vault without an account | `docs/vault/` |
| Learn IBM Cloud client-to-site VPN and certificate revocation without an account | `docs/vpn/` |

The courses are published at <https://www.commsology.com/courses/>. This repository holds the
generated static site (`docs/`), which you can open in a browser or serve from any web server.

## Status

The course content comes from tutorials that were written and run on lab clusters in IBM Cloud.
Product behaviour changes: check a procedure against your own environment before you rely on it.

## Use it locally

```
python3 -m http.server --directory docs 8000
```

Open <http://localhost:8000>.

## Contributions

This repository is published from a private source repository, and each publish replaces its files.
Pull requests and issues are not accepted here. To contact the author, use the contact details on
<https://www.commsology.com>.

## Licence

Apache-2.0. See `LICENSE`.
