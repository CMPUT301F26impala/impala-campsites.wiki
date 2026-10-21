Very basic psuedocode explanation of what user objects should look like. Eventually We'll need to update our CRC to be like this

```
class User {
    val deviceId: String;
    val entrantId: Entrant_ID | null;
    val campsiteOwnerId Campsite_owner_ID | null;
    val hasAdminPrivs: boolean;
}

class Entrant {
    val profileId;
    val name;
    val profilePicture;
    val phoneNum;
    val lotteries;
    val reservations;
}

class CampsiteOwner {
    val campsiteOwnerId;
    val campsites;
    val lotteries;
}
```