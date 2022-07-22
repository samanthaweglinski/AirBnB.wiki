# Welcome to the Propdnd Wiki!

## Database Schema Image with Relationships

<img width="821" alt="Screen Shot 2022-07-22 at 11 30 04 AM" src="https://user-images.githubusercontent.com/32751992/180504432-cc01016a-d343-439c-973a-d4e9ba180e91.png">

## Pseudocode of your Redux State Shape
<!-- store = {
    session: {},
    properties: {
        ...normalizedData, optionalOrderedList: []
        },
    reviewsForOneProperty: {
        ...normalizedData, optionalOrderedList: []
        },
    bookings: {
        ...normalizedData, optionalOrderedList: []
        },
    images: {
        ...normalizedData, optionalOrderedList: []
        }
} -->
```js
store = {
    session: {},
    properties: {
        propertyId: {
            propertyData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    }
    bookings: {
        bookingId: {
            bookingData,
            user: {userData of user that booked}.
            property: {propertyData for the booking}
        },
        optionalOrderedList: []
    }
}
```

### Notes:
* When querying property, include reviews, include images
* When the user logs in, hydrate bookings slice of state for that user
* An efficient way to add a review for example, would be to create the review in the database, json the created review to redux, and then add the one review to the store by rereading the old state at the upper level and the nested levels, and then adding the the new review in the normalized data

## Features List
* Properties
* Users
* Reviews
* Bookings