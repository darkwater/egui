These AGENTS instructions apply to the fork on git.dark.red/forks/egui, mirrored to github.com/darkwater/egui.

This repo is to be maintained as a set of patches on top of upstream:

    upstream version-tagged commit -> commit that adds this AGENTS.md -> commit per patch...

If upstream ever adds an AGENTS.md, update the commit from adding this fiile, to prepending this notice to the upstream AGENTS.md.

For now, if a patch that we wrote needs a change, edit that very same commit instead of adding a commit on top.
This is not ideal, but that keeps it simple for now. When this starts to become a problem, we can change it.

Important: do NOT interact with upstream or anything on Github automatically.
You don't have credentials for Github anyway. You may pull code, but no "write" actions such as creating PRs.

Side note: this system is probably also applicable for any other forks we keep of projects on Github.
