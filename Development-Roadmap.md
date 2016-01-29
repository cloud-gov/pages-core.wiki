We’re developing this project in agile sprint cycles of one to two weeks at a time. Before each sprint, we’ll plan out what issues we are going to address, and after each sprint, we’ll make roadmap adjustments based on what we learn. 

This is a general outline of development phases for this project. Sprints will be based on working through these phases.

## Proof of concept

Make it easy for government employees to launch a new static website, edit it over the web, and host it cheaply and securely.

- [x] Fork template or add a site
- [x] Set up GitHub web hook
- [x] Configure web-based editor for metadata values
- [x] Open site in web-based editor
- [x] Publish site to static host


## Collaboration

Allow users to share access to sites and collaborate on content development.

- [x] Add users to edit existing sites
- [x] Manage fork-and-pull workflow for users without commit access [#189](https://github.com/18F/federalist/issues/189)
- [x] Lock files while others are editing [#190](https://github.com/18F/federalist/issues/190)
- [ ] Include block library for common components [#191](https://github.com/18F/federalist/issues/191)
- [x] ~~Additional service plugins, like .gov search and digital analytics program code~~ would be addressed by the above item
- [x] Build notification alerts


## Scalability

Move to a scalable production architecture.

- [x] Security: lock down api permissions, lock down who can sign up
- [x] handle safe plugins [#186](https://github.com/18F/federalist/issues/186)
- [x] Publish to an S3 bucket
- [x] Route with CloudFront
- [x] Allow for custom domains
