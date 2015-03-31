<h1>Adding a Model</h1>

**In Solution Explorer, right click the Models folder, select Add, and then select Class.  **
After I followed the above steps I was prompted to give my new Model a name which we called Movie.

**Add the following five properties to the Movie class:**
Adding the five properties to the Movie class allowed me to start a movie database which will map each movie into a table.

**Add the following MovieDBContext class:**
Adding the MovieDBContext class will handle fetching, storing and updating in the movies in the movie database.

**Removing using statements:**  Allows us to remove using statements that are not in use.

<h1>Classroom Assignment</h1>

****What is a DBContext<Movie>? ** (use the C# names "generics" and "collection")**
Constructs a new context instance using conventions to create the name of the database to which a connection will be made. By convention the name is the full name (namespace + class name) of the derived context class. For more information on how this is used to create a connection, see the remarks section for DbContext.

**What is the {get; set;) syntax, and what does it do.**  Get and set are accessors.  Get returns a value of the property type.  It must return information requested.  Set returns the value name.  It prints out the actual answer of the property 