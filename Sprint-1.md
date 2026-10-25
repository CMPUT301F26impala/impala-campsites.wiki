# Sprint 1

## Planning

We planned this out in our Tuesday, Oct 20 lab session. In the lab session itself we initialized our Android Studio project, imported our Theme.kt, and generally discussed our plan of execution.

We had a discussion in the lab section about how we wanted to handle authentication, eventually landing on that we would have a Firebase Anonymous Auth system that associated the device ID with a User record, and that User record would be a small thing that points to an Entrant record, a Campsite Owner record, and an isAdmin flag. This allows us to, for example, if a campsite owner gets banned by an admin, that user can still use their entrant side of the app.

We then divvied up our work for the next week. This was likely the hardest part, because at the beginning we have *0* code, so we can't really just hand out user stories to people because all of our user stories depend on eachother somewhat, with things like the data structures of Campsites, or needing authentication, etc.

What we ended up on was the following
- Liam: Research Firebase Anonymous Auth, set up the auth flow, the User record, and make the Login screen as shown in our storyboards
- Minh: Create the underlying Campsite data class and setting up a local Firebase emulator to be used in our automated testing
- Sam: Creating `CampsiteRepository`, a class with a lot of helper functions for getting/setting Campsites, to be used by the various screens and MVC pieces in the app.
- Logan: Creating the 'Browse Campsites' screen, which is shown as the 'Search' tab in the entrant storyboards, and the 'Campsites' tab in the campsite owner storyboards.
- Ben: Creating the 'Campsite Details' screen to match the spec shown in both the entrant and the campsite owner storyboards
- Hridey: Creating the 'Edit Campsite' screen and the 'Create Campsite' screen, both of which are outlined in the storyboards.

Together, this work will complete User Stories 01.01.01, 01.01.02, 01.01.03, 01.01.04, 01.01.05, 01.09.01, 02.01.01, 02.01.02, 02.01.03, 02.01.04, and 02.03.01. Due to the nature of how we split up the work, we can't say that a single person did each of the user stories (except for Liam, where his work was scoped to 01.09.01).

We all worked on our own branches, and the plan is that, the Campsite model and repository PRs will be merged into main first while the UI is created with skeleton data, independent of the actual classes. Once merged, Logan, Ben, and Hridey will rebase their branches onto main and hook up their pages to the actual CampsiteRepository.

The various UI branches will start with a shim piece of code to flip between the entrant and campsite owner views, but once Liam finishes authentication and the PR is merged, that shim can be removed.

## Post-Sprint Reviews

TBD: Sprint Not Over yet