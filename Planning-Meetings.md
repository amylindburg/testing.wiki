Major decisions affecting the Roadmap and/or Project Scope occur during these meetings; decisions made elsewhere should be considered only as suggestions. 

The expected outcome of a Planning Meeting is to define the next iteration (sprint) and/or milestone of the project.

### Who participates?
Planning Meetings include the following interested parties:

| Title | Role |
|---|---|
| Maintainers | drive the meeting |
| Contributors | provide feedback, offer advice, and make propositions |

Maintainers of other Docker subsystems (Engine, Distribution, …) are welcome to attend the meeting on an optional basis unless their presence is explicitly requested. This may be the case if the focus of the meeting is the interaction of such subsystem with Swarm.

### When do Releases occur?
Swarm releases happen in lockstep with Docker, that is, major versions are released at the same time as Docker Engine.

Since minor versions are meant to address critical bug and security fixes, by definition they won’t be coordinated. For instance, if a major bug is found in the engine that requires a minor release bump, there is no need to release Swarm as well as long as it’s not affected by it.


Release candidates on the other hand follow a different pattern as issues reported by the community will dictate how often new candidates need to be pushed.

### How does the content of a Release Milestone get defined?

Milestones are defined as follows:

1. Maintainers triage the Community backlog and organize the Milestones
2. Milestones get reviewed during Planning Meetings where Contributors and other Maintainers have the opportunity to provide their feedback. 

Items might be moved to different Milestones or discarded altogether based on the outcome of the meeting.

### What's the agenda of the meeting?

Meetings center around the Release Project Page, for example: [0.2.0 Beta](https://github.com/amylindburg/testing/wiki/0.2.0-%22beta%22):

1. Review the Release Goals
  * Update as needed
  * Ensure that there is a GitHub Issues that represents each major goal
2. Tracking
  * Review progress on the Release Waffle board 

### How do I join the meeting?
Currently, Swarm Planning is a fortnightly meeting taking place on Mondays.
