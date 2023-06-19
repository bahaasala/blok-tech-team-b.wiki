# MVC structure

Is an architecture pattern that split an application into three main logical components. We mainly used this architecture for our server code and views. This helped us to organize our constantly growing app. And avoid a lot of merge conflicts due to working in different files instead of one big server.js file.

## Model
The model is responsible for managing our data, but mostly data that comes from and is sent to our database. This helps keep data related code out of the main server.js file. We wanted to implement Mongoose in our app. In short, in our Schemas map, we have separate schema files that manages the sent data formats from the controller. The schema itself sends the information to our database.

Our model manages data such as:
* Booking data
* Connection to the database
* Trip data
* User data

Here's an example of a mongoose model we use.

```javascript
const bookingSchema = new mongoose.Schema({
  user: {
    type: mongoose.Schema.Types.ObjectId,
    ref: "User",
    required: true
  },
  created_at: {
    type: Date,
    immutable: true,
    default: () => Date.now()
  },
  updated_at: {
    type: Date,
    default: () => Date.now()
  },
  date_range: availabilitySchema,
  room: roomSchema,
  price: Number,
  destination: {
    type: String,
    required: true
  }
})
```

## View
The view is responsible for rendering a presentation of the model in specific formats. Just like all of our previous A1 assignment, we used the templating engine EJS. We divided our views into: Layouts, Partials and main view pages. A layout is a piece of the main view pages. This consists of common boilerplate code, such as DOCTYPE, HEAD, META etc. The partials consist of three files. An animated loading screen, that plays while the app is loading, a header and a footer partial. The reason why dividing this is useful, is because if you want to change a small part of code you can do that in a single file instead of a whole set of completed files. This safes a lot of time in the long run.

## Controller
The controller is responsible for the input of the user. Which 

> References:
>
> - 