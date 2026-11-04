# Sprint 2

## Planning

We now had a campsite object, and, arguably more importantly, robust conventions on how MVC and firebase interaction would work in our app. As well as good conventions around UI design.

Remaining on our 50% checkpoint workload was the Lottery and the Reservation. We left both of these till this sprint because they don't talk to eachother that much beyond IDs and they could easily be done in parralel.

We split into two groups:
- Logan, Hridey, Ben: Lottery
- Sam, Minh, Liam: Reservations

We didn't explicitly outline which user stories or other things we would do, although we had the general plan that Logan, Sam, and Minh would do the backend, while Hridey, Liam, and Ben would do the frontend.

We made sub-group chats for each half, and continued working throughout the week while talking to eachother on parts where the two halves interacted.

## Post-Sprint Reviews

In order of them happening:
- We went through at the end of the lab session to clean up the previous sprint's work and address a few missing methods in CampsiteRepository.
- We merged Logan's LotteryModel and LotteryRepository, encompassing the data structure and backend for the Lottery part.
- We merged Ben's Campsite Details page, which technically was from Sprint 1 but we held off on that original PR to just add in the Sprint 2 related stuff like the "Join Lottery" button on that page.
- Logan created classes for EntrantProfile and CampsiteOwnerProfile, which were things that plugged in to Liam's User class and enabled the two different user types to see two different home pages and relevant content on every screen.
- We merged Sam & Minh's ReservationModel and ReservationRepository, encompassing the data structures and backend for the Reservation part.
- In the meeting itself, we merged Hridey's Lottery Form page, which covered editing and creating Lotteries
- In the meeting itself, we merged Liam's Reservations View page, which enabled viewing any existing or past reservations.

The only things we didn't get to are the View Lotteries page, and the Book/Create Reservation page. Logan & Minh agreed to work on these over the next two days to be ready for Friday. And then the remaining project deliverables were dolled out to be completely between Tuesday night and Thursday night, in a little mini-sprint
- Sam would create the UML documents
- Liam would clean up the CRC to represent any new changes and also address TA feedback from the previous part
- Hridey would clean up the UI Mockups & Storyboards to address TA feedback from the previous part
- Ben would work on adding KDocs everywhere there wasn't
- Logan & Minh would work on the final UI pages that we didn't get to during Sprint 2

In between all of this, we made a mutual agreement to try and work on adding more Tests when we had time.