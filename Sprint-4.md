# Sprint 4

## Pre-Sprint Recap

This sprint consists of everything after our Nov 24 lab meeting, we only had between Tuesday the 24th, and Monday the 30th to get this stuff done, so we wouldn't have another lab session to review and merge PRs.

With that in mind, we were vigilant in planning sprint 3 to get as much done as physically possible, so that sprint 4 could just be tidying up, and we got mostly there.

Our things left to do were:
- The notifications & messages admin UI
- Liam had a PR up for the messaging system for entrants/owners, but it just needed to be wired in to the various buttons in the app and also a couple UI improvements
- The UML and CRC documentation
- A few minor updates to our storyboards to show that the newly submitted user stories were covered.
- General bug testing the app, writing a few more tests, anything of that nature.

We also decided we wanted to do a Wow Factor, because who doesn't like a bonus 2%! What we landed on was a map view with pins over all of the campsites you've visited, and a small entrance animation for it, so you could press 'Places you've been' on your profile page and see this nice visualization of it.

With that in mind, we divided work as follows:

- Logan: The Wow Factor implementation, along with the Messages admin UI
- Hridey: The Notifications admin UI, as well as the Storyboard/Mockup changes
- Liam: Finishing up the messages UI, as well as the CRC docs
- Sam: The UML changes
- Ben: Writing more integration tests across the app
- Minh: Bug testing and code review

## Post-Sprint Recap

Things happened in approximately this order:
- We started by cleaning up a few open PRs from the previous sprint, we merged the reviews admin page (Logan's work), the Profile admin page (Hridey's Work) the QR Code displaying (Ben's work)
- Logan made a very small PR to just add in the navigation skeleton for the messages/notifications admin page
- Liam completed the messages UI and it was merged in
- Logan forked off Liam's branch, did the admin UI for messages, and that was merged in
- Ben finished adding 2 new integration tests covering new flows in the app (joining a lottery, and testing some admin functionality) and these were merged
- Hridey finished the notifications admin UI and it was merged.
- Liam finished the CRC and it was placed in docs_final as well as the GitHub Wiki
- Sam finished the UML and it was placed in docs_final as well as the GitHub Wiki
- Hridey finished the new UI Storyboards & Mockups and it was placed in docs_final as well as the GitHub Wiki
- Logan pushed a 'final fixes' PR with a few small bug fixes
- Ben & Minh both went through and filled in the missing KDocs

At this point, it was Monday morning, the project was due in 4 hours, and we were done!!!!