# Sprint 3

## Pre-Sprint Recap

This sprint started with our Nov 17th meeting, where we demoed part 3 to our TA and then started discussion part 4.

Over reading week, Logan created a github discussions post outlining all of the things that had to get done for project part 4. Generally, the list was:
- Notifications
- Messages
- Image Uploading
- Autodraw lotteries
- QR Codes
- Github Actions
- The Profile Editing/Deletion
- Admin UI

Later added was also the review functionality, the requirements sort of were ambiguous, so we made a decision to treat a rating + a review as one Review object that had both fields. These objects would be created and deleted together.

We used that list to split up our work as follows:
- Logan: Images, Auto-Draw Lotteries (the two things that required paid firebase features that we wanted to circumvent), and Reviews
- Hridey: Admin UI
- Sam: Messaging backend
- Liam: Messaging frontend
- Minh: Notifications
- Ben: QR Codes

## Post-Sprint Recap

Things happened in approximately this order:
- We were told we can't use non-firebase services for image uploading or server functions. So we came up with using files as ByteArrays for images stored in Firestore documents, and then using Github Actions scheduled jobs for drawing lotteries.
- Logan merged the image uploading code, which compressed images to webp, stored them in firebase as a Blob, and then decoded them to a bitmap to show in Android
- Logan merged a Github Action that runs every hour and auto-draws any lotteries that were due to draw in that previous hour.
- Minh merged a change to make our Repository classes all Singletons so we didn't have to pass props around so much, very nice DX change
- Logan merged the review creation screen, just expanding off of the old Rate button
- Minh merged Notifications, which again used Github Actions to access the firebase admin SDK and send the pushes
- Logan merged the View & Edit profile pages, this was just a dangling job that we said whoever has time to can get to it.
- Sam merged the backend for the messaging system.
- Ben merged the QR code generation code, and Ben & Logan together made the deep link handling code to scan QR codes.
- Logan merged the Review page

In the meeting on Nov 24th, at the end of the sprint. Hridey and Logan finished up and merged the profile admin screen, and Liam showed us he was very close to finishing the messages UI.
