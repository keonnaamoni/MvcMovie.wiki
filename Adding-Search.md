<h1>Classroom Assignment</h1>

**1.  Does the Search function use a Get or a Post?**  Why?

The search function is using a "Get" function because the user is searching for movie data that the browser has to search and get to return back to the user.


**2.  How does the controller filter the movie results?**

By creating a variable query list and by another filtering component such as genre.  It uses a the LINQ method
                           from d in db.Movies
                           orderby d.Genre
                           select d.Genre;

            GenreLst.AddRange(GenreQry.Distinct());
            ViewBag.movieGenre = new SelectList(GenreLst);


**3.  How does the controller know if the user just pressed search (or looking at all the movies)?**
The controller is prompted by the user input.  So if the filter is set to all, it will show all movies in the database.  If there is data entered into the search field and the browser returns the criteria per the search then the controller is prompted to honor the search.

