# Ansible collections from GitHub are never updated

## Current behavior
Renovate can't look up a collection that is installed from a github.com URL: `Failed to look up github-tags package https://github.com/k3s-io/k3s-ansible.git: no-result` (see the Dependency Dashboard issue)

## Expected behavior
Renovate proposes the update of k3s-ansible from 1.2.2 to 1.3.0.

