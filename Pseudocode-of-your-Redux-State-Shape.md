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