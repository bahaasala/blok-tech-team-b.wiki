# MVC structure

Is an architecture pattern that split an application into three main logical components. We mainly used this architecture for our server code and views. This helped us to organize our constantly growing app. And avoid a lot of merge conflicts due to working in different files instead of one big server.js file. Before starting the project we made a MVC structure to start make sense of this complex architecture. Later we added extra routers, schemas controllers etc if those were necessary.

![Scherm­afbeelding 2023-06-19 om 15 27 37](https://github.com/bahaasala/blok-tech-team-b/assets/118165939/f8d6ce89-1147-4096-98f3-b285d9a4a033)

## Model
The model is responsible for managing our data, but mostly data that comes from and is sent to our database. This helps keep data related code out of the main server.js file. We wanted to implement Mongoose in our app. In short, in our Schemas map, we have separate schema files that manages the sent data formats from the controller. The schema itself sends the information to our database.

Our model manages data such as:
* Booking data
* Connection to the database
* Trip data
* User data

Here's an example of a mongoose model we use:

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

Our view manages pages such as:
* Account
* Booking and details
* Login
* Not found
* Register
* Trips
* Wishlist

## Controller
The controller is responsible for the input of the user. It handles things like logging in, creating a review etc. Sometimes it needs to send that data to the model. Dividing all these controllers into each specific task helps with keeping it organized and easy to read. It also helps to keep the server.js file short. When directed to a specified route in your browser, the route files uses the necessary controller file to make the website function correctly.

Our controller manages functions such as:

* Managing your account settings
* Logging in
* Adding trips to your wishlist
* Deleting your account
* Changing your password
* Checking your trips

Here's and example of a controller and router we use:

```Javascript
const { db } = require("../connect")
const bcrypt = require("bcrypt")
const User = require("../schemas/User")

const loginController = async (req, res, next) => {
  try {
    res.render("login.ejs", {
      title: "Login",
      loginFailed: req.session.loginFailed || ""
    })
    req.session.loginFailed = null // Clear the login failed message
  } catch (err) {
    next(err)
  }
}

module.exports = loginController
```

```Javascript
const express = require("express")
const router = express.Router()

const startpageController = require("../controllers/startpageController.js")
const authController = require("../controllers/authController.js")
const addUserController = require("../controllers/addUserController.js")
const loginController = require("../controllers/loginController.js")
const registerController = require("../controllers/registerController.js")
const tripsController = require("../controllers/tripsController.js")

router.post("/register", addUserController)
router.post("/login", authController)

router.get("/", startpageController)
router.get("/login", loginController)
router.get("/trips", tripsController)
router.get("/register", registerController)

module.exports = router
```

> References:
>
> - MVC Framework - Introduction. (z.d.). https://www.tutorialspoint.com/mvc_framework/mvc_framework_introduction.htm#:~:text=The%20Model%2DView%2DController%20(,development%20aspects%20of%20an%20application.
> - Wikipedia contributors. (2023b). Model–view–controller. Wikipedia. https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller