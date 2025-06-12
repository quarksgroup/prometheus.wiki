## Syncing with the main repo

We DO NOT modify the `main` branch directly, so that syncing with the original repository will be easy. We need to sync with the original repository to capture security fixes, add important updates, and manage features.

The `main` branch is only modified during sync with the original repository.

## Custom deployment branch

Modification should be made under the branch with the names formatted as `v{major}.{minor}.{path}`. A new branch is created after syncing with the original repository and manually making modifications.
Docker images are created from those branches.

## What to modify

The main file to edit is under `web/ui/mantine-ui/src/App.tsx`. We remove all the routes except `/query`.
And the main `Readme.MD` to reflect what is in one of the branches.