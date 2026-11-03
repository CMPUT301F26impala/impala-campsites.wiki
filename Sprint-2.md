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
- TO COME: Merging Hridey's Lottery work and Liam's Repository Work

Additionally, thought it wasn't discussed in the original Sprint, Sam started the UML diagrams and got ~80% of the way through it before our meeting on Tuesday, Nov 3

Our plan for the last few days of Project Part 3 is to use Nov 3 through 6 to review the Sprint 2 code, fix up bugs, and complete the final pieces of the deliverables like updating the CRC & Mockups