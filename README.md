# Welcome to the AGYNAMIX Studio Community Hub

This is the official place to find downloads, report bugs, and ask questions.

* **Report a Bug:** Please use the **[Issues tab](https://github.com/AGYNAMIX/studio-community/issues)**.
* **Ask a Question:** Please use the **[Discussions tab](https://github.com/AGYNAMIX/studio-community/discussions)**.
* **Get Downloads:** All official builds are available on the **[Releases page](https://github.com/AGYNAMIX/studio-community/releases)**.

## Website release archives

Publishing, editing, unpublishing, or deleting a public release triggers the
Studio Website build so both language versions of the release archive pick up
the updated release list. Configure the repository Actions secret
`STUDIO_WEBSITE_ACTIONS_TOKEN` with a fine-grained token scoped to
`AGYNAMIX/studio-website` and **Actions: Read and write** permission. If the
refresh fails, rerun the dispatch job or run the Studio Website build workflow
manually.
