Attendance:
  
 Minh  
 Sam  
 Ben  
 Hridey  
 Liam  
 Logan  

We decided to split up into two teams for the next sprint focusing on lotteries and reservations  
Lottery: Logan, Ben, Hridey  
Reservation: Minh, Liam, Sam  

Reservation Summary discussed during the meeting:

1. Reserve page 
2. Accept the conditions 
3. Pick campsite for multi lottery (say the name of the site if one else have a pick thing)
4. Then a dialog with confirm reject, then it shows up in your reservations 
5. Need a cancel reservation thing
6. Message is for part 4 
7. Decide what to put on active past cancelled reservation 
8. User id needs to be carried over from campsite details: Will call a function to get the id from the backend 

side note: material3 colour scheme primary sets our thing as a primary colour with all colours typohraphy preloaded (for other ui users)
  
Meeting Summary:

1. Be clear with each other about what you can do in reading week
2. Demo on Tuesday after reading week
3. Dummy data is okay, grading is done if we did the actual project, make sure the app works specially the backend. Show the logic works.
UI is secondary. Ideally it should work smoothly on what we show, though it’s okay if it crashes, ideally sequence should be shown.
4. No need for a button to perfect everything for the users auth and data, just show TA the app works
5. DOUBLE CHECK the expiry for your firebase, set it to december 31st. No need to build a whole apk file for demo 1. Just need the app running in the emulator. 
6. Don’t need CI for this demo 1, but it can be delayed for part 4 without consequences. 


What we're doing this week:  
Minh & Sam: Create the Reservation class and set up the lists for the Reservation class  
Ben: Joining lotteries, joining and leaving waitlists from the campsite details screen  
Hridey: Lottery forms (create and edit), KDocs for Campsite forms
Liam: Create the UI for displaying reservations  
Logan: Create the Lottery class and set up server functions to automatically choose the winners