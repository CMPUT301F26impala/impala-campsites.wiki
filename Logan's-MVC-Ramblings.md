## The Problem
So, today in class Prof. Campbell made it clear that **a controller can only have one model, and a view can only have one controller.**

This kind of raises some issues for us, because it was my understanding previously that like `CampsiteList` would be a model, `LotteryList` would be a model, etc.

This kind of way of doing things will not work. Take for example the "View Campsite Details" screen, this screen shows all the details of a campsite (so it needs `CampsiteList`, but it also needs to know if the campsite is in a lottery (needs `LotteryList`) and then also if the current user is in that lottery (so it needs `EntrantList`). This is one View depending on three models, and the "Join Lottery" button controller would need to talk to all three of these models as well.

## My Proposed Solution
So, my proposed solution to this is that, our Firebase tables themselves are not Models, but they exist in a separate `data` folder as `CampsiteRepository`, `LotteryRepository`, etc. This mirrors what we did for Firebase in Lab 5, and it means that the firebase code for a given piece of data only exists in one place.

Then, each of our screens gets it's own Model, View, and Controller, that can themselves use any number of our data repositories. So `CampsiteDetailsModel` would under the hood talk to `CampsiteRepository`, `LotteryRepository` and `EntrantRepository`, and it's model class would have the data properties `campsiteName` `campsiteDescription`, etc, but also it will have `hasActiveLottery`, and `isUserInLottery`, etc. The setter methods on this model can also talk to the various data repositories (eg, the "setEnrolled" method would get the users name from `EntrantRepository`, add it to the lottery in `LotteryRepository` and then update it's data to set `isUserInLottery` to true.

```
MainActivity.kt
CampalaApp.kt
...
/data
  Campsite.kt - The data class that one campsite is (like our `City` class in lab 5)
  CampsiteRepository.kt - The class that connects to Firebase and exports all of the getters and setters
  Lottery.kt
  LotteryRepository.kt
  ...
/entrant
  /search_campsites
    SearchCampsitesModel.kt - A model that contains things like the currently selected filter/search options and the campsites that fit them, since it isn't the CampsiteRepository itself, it can do the filtering logic in here so the screen itself doesn't have to
    SearchCampsitesController.kt
    SearchCampsitesView.kt - The actual screen itself, it just takes the pre-filtered results from the model and displays them. This cuts down on the amount of logic we need in the View and it can just handle displaying things
  /campsite_details
    CampsiteDetailsModel.kt - Aggregates all the information on the campsite, any lottery it's currently in, and if the current user is in that lottery
    CampsiteDetailsController.kt - The various enroll buttons and logic for handling their presses
    CampsiteDetailsView.kt - The screen that shows it all
  ...
/campsite_owner
  ... - Pretty much same structure as above
/admin
  ...
```

## One final thing: Buttons in controllers
Buttons can go in controllers, but remember that the controller can't render things based on the data in the model because it doesn't get an update function. This means that, for example in the campsite details screen, IF the join button is in the controller, the logic to display either "Join Lottery" or "Join Waitlist" can't be in the button itself because that depends on the model.

There are two possible solutions to this:
1) either to just render the button in the View, and then just have the view call methods on the controller (eg: `handleJoinLotteryClicked` `handleJoinWaitlistClicked`, etc)
2) Have the controller have a `RenderJoinLotteryButton` method, a `RenderJoinWaitlistButton` method, etc, and the View can do the filtering logic to decide which one to actually render.

I'm fine with either of these, and I'm open to opinions.

And then lastly, Text Inputs can't really go in the controllers. I'm writing this as I'm building the search bar, and all TextInput's need to take in the value currently being written as a string itself. If `SearchCampsitesModel` has `searchString` on it as a property, a text input in the controller couldn't access this, and therefore couldn't render. So, the solution I'm going to use is to just render the TextInput inside the view, and have the controller export `onSearchInputChange` which takes the newly typed string and puts it in the model.