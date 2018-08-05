``` js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'robfarb',
        avatarUrl: './profile/img.jpg',
        firstName: 'robert',
        lastName: 'farb',
        email: 'farb.robert@gmail.com',
        zipCode: 94103,

      },
      2: {
        id: 1,
        username: 'sampleuser',
        avatarUrl: './profile/img2.jpg',
        firstName: 'bob',
        lastName: 'smith',
        email: 'farb.robert@gmail.com',
        zipCode: 94103,
      }
    },
    listings: {
      1: {
        id: 1,
        title: 'Garden by the Sea',
        hostId: './profile/img.jpg',
        description: 'Pitch your tent in a pretty private flower garden in a charming coastal town less than an hour from San Francisco.',
        iconUrl: './images/gbysea.jpg',
        priceDaily: 50,
        address: '123 Sandy Coast Dr. Bolinas, CA 94103',
        lat: 19.96233,
        long: 19.96233,
        isGlamping: true,
        isPrivate: true,
        petFriendly: true,
        isToilets: false,
        maxCapacity: 5,
        hasShowers: false,
        checkinAfter: '3 PM',
        checkoutBefore: '12 PM',
        listingPhotoIds: [1, 2, 6, 5],
        listingBookingIds: [1, 3, 5, 7],
        listingReviewIds: [1, 2, 3, 4, 5],
        listingActivityIds: [5, 6, 7, 8, 9]
      }
    },
    bookings: {
      4: {
        id: 4,
        guestId: 4,
        listingId: 6,
        checkIn: '07/08/2018',
        checkout: '08/01/2018',
        totalGuests: 4
      },
      8: {
        id: 3,
        guestId: 7,
        listingId: 6,
        checkIn: '10/30/2018',
        checkout: '11/03/2018',
        totalGuests: 2
      }
    }
    reviews: {
      10: {
        id: 10,
        userId: 5,
        listingId: 4,
        reviewBody: "I had such an incredible time staying at the Lakeside cabin in Tahoe!"
      },
      11: {
        id: 11,
        userId: 8,
        listingId: 6
        reviewBody: "Waking up to the beach in Northern California every day was inspiring"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentBody: ["Comment cannot be blank"],
  },
  session: { currentUserId: 25 }
}

```