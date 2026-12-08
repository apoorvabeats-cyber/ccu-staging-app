# CCU staging site (test only)

This repository holds one workflow. It builds a copy of the Critical Care Universe site from a pinned commit of the main repository, points it at the **staging** Supabase project, and publishes it with GitHub Pages. It is for tests only.

- No site files are stored here, so the premium files never enter this repository's history.
- Runs are manual (`workflow_dispatch`). The staging project is fixed in the workflow; there is no input that can change it.
- The build refuses to publish if the production project address appears anywhere in the output.
