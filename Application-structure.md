For our app, we are using the following NPM installs: 
* Node.js:
* Express: Required to create a web server.
* BCrypt: Provides functions for hashing and comparing passwords.
* Express-session: Enables session management.
* EJS: For using templates to generate HTML pages.

In my application, I have carefully structured the server-side and the client-side workflow to ensure smooth operation from the start to the user's feedback.

The first step in this workflow is establishing a connection to the database within the server:
```javascript
// connect to MongoDB
const connectDB = async () => {
  try {
    await connect();
    app.listen(port, () => {
      console.log(`Explora listening on port ${port}`);
    });
  } catch (err) {
    console.error("Failed to connect to MongoDB:", err);
  }
};
connectDB();
After that, I configured the server to handle static files. This ensures that essential files like CSS stylesheets and client-side JavaScript are accessible to users. I also implemented a templating engine with layouts:

// set templating engine
app.use(expressLayouts);
app.set("layout", "./layouts/layout");
app.set("view engine", "ejs").set("views", "views");
```
Afterward, I proceeded to structure the routes of my application, handling both GET and POST requests. Here is an example of a GET request route of the homepage:

```javascript
// routes GET requests
app.get("/", async (req, res) => {
  try {
    const user = await db.collection("users").findOne({ first_name: "Bahaa" });
    const trips = await db.collection("trips").find().toArray();
    res.render("index.ejs", {
      title: "Home",
      user: user,
      trips: trips,
    });
  } catch (err) {
    next(err);
  }
});
```
In this specific GET request route, I retrieve user data from the database and fetch all trips to display on the homepage. The homepage is rendered using the "index.ejs" template, which serves as the view for this route. By populating the template with the retrieved data, I can dynamically generate the content of the homepage for the user to see.

formatDate
Additionally, within the route, I apply a date formatting process to ensure that the date is presented in the desired format, such as "23-05-2023" instead of "2023/23/05". This formatting step helps to standardize the date representation.

After formatting the date, I pass it as a variable to the view. This allows the user to see the properly formatted date when the view is rendered, providing a more user-friendly experience.
```javascript
// format date
const formatDate = (dateString) => {
  const date = new Date(dateString);
  const year = date.getFullYear();
  const month = String(date.getMonth() + 1).padStart(2, "0");
  const day = String(date.getDate()).padStart(2, "0");

  return `${day}-${month}-${year}`;
};
trip.availability.forEach((available) => {
  if (available.start_date) {
    available.start_date = formatDate(available.start_date);
  }
  if (available.end_date) {
    available.end_date = formatDate(available.end_date);
  }
});
```
Files structure
This is how my folder structure looks like. A well-organized folder structure is essential for a professional and organized application. It makes file management easier, improves collaboration, and reduces issues.