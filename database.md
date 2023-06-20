# Database structure

The application that we are developing requires a database to save and read data to/from. This data will exists outside of the session of the user, and can be read on various devices and from multiple locations.

Our application in particular will require (at least) 3 collections/models.
- The user
- A booking
- A trip (destination)

## User model
The user model will house all the data of a user. A user entry is synonymous to an account in this case, as technically multiple users(people) can access the same account. The following information will be saved from the user:
- First name
- Last Name
- Email
- Password (hashed)
- Created at date
- Updated at date
- Image url (profile picture)
- Saved trips (trips the user has wishlisted) - related to the trip model
- Booked trips (trips the user has actually booked) - related to the trip model
- Seen trips (trips the user has seen and skipped) - related to the trip model

## Trip model
The trip model will house all the data of a trip or destination. This is something the user is able to scroll through and book. There are various options the user can select, like a room or their availability. The following information will be saved for any given trip:
- Slug (url identifier)
- Description
- Image url (cover image)
- Created at date
- Updated at date
- Duration
- Date range (list of available date ranges)
  -- Start date
  -- End date
- Rooms (list)
  -- type
  -- gender
  -- price
- Price
- Destination (location)
- Images (Extra images the trip can display)
  -- Image url
  -- Image alt

## Booking model
The booking model will house all the data of an individual booking (from a user on a trip). This is somewhat similar to the trip model, but has more information related to the user and keeps the relevant trip information. The following information will be saved for a booking:
- User (what user has booked this trip)
- Trip
- Created at date
- Updated at date
- Date range (the selected availability)
  -- Start date
  -- End date
- Rooms (the selected room)
  -- type
  -- gender
  -- price

## Review model
In order to use most (if not all) of our features, we added a reviews functionality that lets users leave a comment on a trip. The following information will be saved for a review:
- User
- Trip
- Booking
- Created at date
- Updated at date

The mapping of these models was done with schema's, specifically using mongoose.

# Mongoose
Because the database models are getting more and more complex, a package like mongoose is critical in keeping structure and type safety in a project. Mongoose prevents the database queries from inserting or deleting the wrong data in the collections and also prevents it from being inserted in the wrong location. 

Mongoose even lets the developer validate the data to make sure its within certain paramaters, like a number that has to be 1 - 99. This relieves some (not all) of the responsibility from the API routes to make sure no wrong values get inserted into the database. This does not mean data validation can be ignored in all other places, but it is a good fallback for when validation is missing in the API route.

To make a schema you can simple create a const with a new mongoose.schema. A schema works similar to a json object, as you can see in the image below.

![](./images/schema_example.png)

As you might be able to see you can define multiple schema's and combine them, like We did with room: roomSchema for example.
In these schema's you can also define types. The updated_at needs to be a javascript Date, price needs to be a Number and a user needs to be a single valid MongoDB ObjectId. If the Id doesnt exist in the User collection, an error will be returned. This way you can make sure that the database always houses valid data.

You can even define javascript functions that run before or after a model is saved or deleted, like updating the 'updated_at' field or logging a message.
Mongoose also has the functionality to add custom queries that can chain queries, like finding and updating a field in one sweep. 
I HAVE NOT MADE THIS YET. WILL BE ADDED LATER.

The last thing you need to do is export the schema as a model, after which you can use the model in any of your API's. 

## Using Mongoose models
To use the model you first have to import it to the relevant file:
```js
const User = require("./User")
```

After this you can perform all kinds of actions on the model. 
For example, you can create a new object and save it to the database collection.
```js
// Create a new booking
    const newBooking = new Booking({
      user: savedUser._id,
      date_range: {
        start_date: new Date("2023-06-08"),
        end_date: new Date("2023-06-10")
      },
      room: {
        type: "room-type",
        gender: "both",
        price: 100
      },
      price: 100,
      destination: "Booking destination"
    })

    // Save the booking to the test database
    const savedBooking = await newBooking.save()
```

To find this entry you can do the following:
```js
// Fetch the saved booking from the database
    const foundBooking = await Booking.findById(savedBooking._id)
```

Once you have found an object you can edit all of it't properties, like:
```js
foundBooking.destination = 'Andere destination'

foundBooking.save()
```

There are also other ways to update the entry, but using things like .update() tends to bypass a lot of the built in safety of mongoose, which is why we will try not to use those queries.

If you have an id-related field(like 'user'), you can populate the property with .populate('user'). This looks at the id and fills in all the other information related to that user. You have to add this when finding or creating a user, because the values of the user can change at any time.
```js
    const foundBooking = await Booking.findById(savedBooking._id).populate(
      "user"
    )
```

To make sure all the code works the way it is supposed to, we have made a few test that go through the CRUD actions of each model. Using a testing framework like Jest this is made very easy. 

# Jest
Jest is a framework that simplifies testing by making js functions that feel straightforward, like 'describe' (for defining what is being tested), 'it' (for what it is supposed to do) and 'expect' + 'toBe' (for what outcomes are expected from a property).

In our tests we create an entry with the model, save that model and then try to find that model in the database using the recently made id. 
When it is found, the expect functions validate all the properties on the found object. 

If one of the functions fail, an error will be shown. Otherwise the test is passed and the model is guaranteed to work correctly.

To be able to chain multiple test together, we made a test-runner file. This has a list of all the tests that need to be run, and just cycles through them all until an error has been found or until all the tests have been passed. 

This file can be run with a script called test that ecexutes with 'npm run test'.

Jest not only works for models, but can be used for anything and everything that processes data, like an API or a util function. The next step would be automatically running this script in a pipeline when a pull request is created/updated.

![](./images/jest1.png)
![](./images/jest2.png)