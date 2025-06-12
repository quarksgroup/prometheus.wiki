## Syncing with the main repo

We DO NOT modify the `main` branch directly, so that syncing with the original repository will be easy. We need to sync with the original repository to capture security fixes, add important updates, and manage features.

The `main` branch is only modified during sync with the original repository.

## Custom deployment branch

Modification should be made under the branch with the names formatted as `v{major}.{minor}.{path}`.
Docker images are created from those branches.