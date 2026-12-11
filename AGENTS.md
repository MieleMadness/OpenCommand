# OpenCommand development instructions

Read the relevant source and GitHub issue before changing behavior. Use local branches and reviewable commits. Run focused local tests, lint and builds and fix failures before publication. Push at an authorized checkpoint. Use GitHub Actions for deliberate CI or release checkpoints.

Keep GitHub as the source and issue tracker, AI Brain as the durable documentation and registry, and AI-Ops as project storage. Keep builds, caches and databases on a local filesystem. Keep host identifiers, credentials, personal paths and private service details out of public artifacts.

Use the OpenCommand Roadmap and repository issues for acceptance criteria, priorities and agent assignments. Develop, package and validate the OpenCommand hub and agent for Windows only. Keep upstream identity separate from OpenCommand release versions. Increment the OpenCommand patch version for development releases, align version-bearing files and record changes in the changelog.

Preserve useful upstream features, original history and notices. Test hardware with least privilege and document optional or unavailable readings. Use loopback for baseline tests and explicit private access for any deployment. Treat performance and a standalone Windows installation as release criteria.

Use Open-Photo's desktop skill conventions when wrapper work begins. Apply UI/UX Pro Max for structure and accessibility, Impeccable for interface review, and Emil Design Engineering for motion or focus interactions when applicable. Use the installed, reviewed version. Record the origin and commit for any copy committed to this repository.
