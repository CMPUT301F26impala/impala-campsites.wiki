### Attendance:

- [x]  Minh
- [x]  Sam
- [x]  Ben
- [x]  Hridey
- [x]  Liam
- [x]  Logan

### Meeting Notes:

User as a class only takes the id and then links to other classes using id like EntreantClass AdminClass or OwnerCLass. They will have device ids (just a dummy example, need an id that cannot be changed). On first boot, check with 3 ids and combine the results to see which one exists. 

If the first time you make an account your device id was setup as admin, you can be admin, campsite owner and entrant.
If the first time you make an account your device id was setup as camp owner then you can be camp owner and entrant.
If your first boot is entreant, then you can only ever be entreant

Camp owner is not able to enter details of a new profile, but Entreant has to set up a whole profile when it first creates an account. That’s why they need to be split up. 

Profile button at top right lets you switch between different profiles.

Liam was the devil’s advocate (x2)

Admin either deletes the profile (but we just hide it in the model, to prevent missing information issues with the lottery system)
In banning we just take away their right of creating campsites, or editing them, and also delete all their campsites and lotteries

For controllers we make them classes, but there’s a very simple interface just to show that they are a controller, simply because their functionality is very nuanced and will be made on the fly.

View has to be a class with a  render content method, the normal way is have a file which just has a big function with private functions like private function image display and the main function just calls this image display

Could also implement create a lottery screen if we are done early. 

### Summary:
1. Talked about structuring our data structures
2. Plan for who's gonna do what
3. Authentication not being a user story but its implementation
4. Organizing our sprint

### Work Completed so far: 
Please refer to Project Part 2 deliverables

### Sprint Planning
Starting first half (first half):

1. Minh: Campsite Model
2. Sam: Campsite Model
3. Ben: Campsite Details Screen
4. Hridey: Create/Edit Campsite form
5. Liam: Authentication
6. Logan: Browse Campsite Screen


