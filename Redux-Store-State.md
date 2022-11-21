```
redux store is the store that holds all the data about spots, reviews, and other features like bookings.
store = {
//the store has the session user data, it all holds all information about logged in users and their credentials.
  session: {},
//the spots in the store has two slice of states, all spots and single spot, all spots has spots data that can be accessed through spotId.
//single spot not only holds all info about a specific spots but it has other slice of states which are spot images and owner data.
  spots: {
    allSpots: {
      [spotId]: {
        spotData,
      },
    singleSpot: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData,
      },
    },
  },
  // reviews has two different slice of states, spots and user.
  reviews: {
    spot: {[reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
    user: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
  }
```