We have a staging repository at

<https://github.com/CERTCC/SSVC-staging>

This repo is private to the project team. We only use it to push content for web preview purposes.

The preview site can be found at:

<https://certcc.github.io/SSVC-staging>

**Note:** Although the staging *repository* is private, the staging *site* is public. 

## Automatic merge

A github action at https://github.com/CERTCC/SSVC-staging/blob/main/.github/workflows/sync_upstream.yml periodically merges 
https://github.com/CERTCC/SSVC/tree/main into https://github.com/CERTCC/SSVC-staging/tree/main

As of this writing, it is currently configured to do so twice a day, but check the `yml` file linked above for specifics.

