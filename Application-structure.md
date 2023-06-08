Our application has specifically been organized and structured on both the server-side and the client-side to ensure seamless operations throughout the entire user experience, from the initial launch to the user gathering valuable feedback. Furthermore, we have taken great care in designing the map structure in a way that facilitates the understanding of the app's architecture, particularly for newly onboarded developers.

By implementing a systematic approach to organizing the various components and functionalities of our application, we aim to create a user-friendly and efficient system. The server-side components have been thoughtfully arranged to optimize performance, reliability, and scalability, while the client-side elements have been carefully structured to provide a smooth and intuitive user interface.

We understand the importance of enabling a seamless transition for new developers joining our team. Therefore, we have devoted considerable effort to structuring the map of our application. This map structure provides a clear and comprehensive overview of how the different modules, features, and interactions are organized and interconnected.

By emphasizing clarity in our development process, we strive to empower developers to take a quick look in the underlying architecture of the application. This facilitates efficient collaboration, reduces the learning curve for new team members, and promotes a good development environment where future enhancements and updates can be seamlessly integrated.

## Workflow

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
```
Afterward, we configured the server to handle static files. This ensures that essential files like CSS stylesheets and client-side JavaScript are accessible to users. We also implemented a templating engine with layouts:

```javascript
// set templating engine
app.use(expressLayouts);
app.set("layout", "./layouts/layout");
app.set("view engine", "ejs").set("views", "views");
```
We proceeded to structure the routes of our application, handling both GET and POST requests. Here is an example of a GET request route of the homepage:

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
In this specific GET request route, we retrieve user data from the database and fetch all trips to display on the homepage. The homepage is rendered using the "index.ejs" template, which serves as the view for this route. By populating the template with the retrieved data, we can dynamically generate the content of the homepage for the user to see.

## formatDate
Additionally, within the route, we apply a date-formatting-process to ensure that the date is presented in the desired format, such as "23-05-2023" instead of "2023/23/05". This formatting step helps to standardize the date representation.

After formatting the date, we pass it as a variable to the view. This allows the user to see the properly formatted date when the view is rendered, providing a more user-friendly experience.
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
## Files structure
This is how the folder structure looks like. A well-organized folder structure is essential for a professional and organized application. It makes file management easier, improves collaboration, and reduces issues, like bugs.

FOTO!!!!!!!!!!!!!!!!!!!

## Log in/register structure
We would like to have

## Security
For the safety of the users used log in data, we have implemented BCrypt 

Bcrypt is a widely used encryption algorithm that enhances the security of passwords and sensitive data. It employs a technique called "hashing" to transform the original information into an irreversible, fixed-length string of characters. This transformed string, known as the hash, is then stored in a database. When a user enters their password, bcrypt compares the entered password's hash with the stored hash to verify its correctness.

**For example, password "password123" would be transformed into "a0$thIg8s7BUz9U68omf4w1AObXpXw11olVbqA2rgLWcQ.D5d6a/3x4u"**

Bcrypt is known for its effectiveness in protecting against brute-force and dictionary attacks, as it introduces a built-in delay factor that slows down the hashing process, making it harder for attackers to crack the passwords. Its implementation in applications ensures that user data remains secure and confidential.


## NPM Installations
For our back-end application structure, we are using the following NPM installs: 
* Express: Required to create a web server.
* BCrypt: Provides functions for hashing and comparing passwords.
* Express-session: Enables session management.
* EJS: For using templates to generate HTML pages.


