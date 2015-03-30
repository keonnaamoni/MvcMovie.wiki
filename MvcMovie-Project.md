<h1>MVC Movie Assignment</h1>

<h2>Create a New Project</h2>
 I was able to create a new project called MvcMovie.

<h2>Selecting MVC</h2>
 Once I selected MVC a new project opened.

<h2>Clicking F5</h2>
  Selecting F5 allowed my project to run.  A new default browser opened and I was able to see the About, Contact, and Home Page of my new web page. 

<h1>Classroom Questions</h1>

What method in what class gets called when you run your application and it displays its first page?
   **Startup Class**  Correct answer:  Set a Breakpoint,  Right click the method and "Go to View", change some data. 

What port is your application running on?
** http://localhost:59639/**

What methods get called when you click on the "About" and "Contact menu items?

**public ActionResult About()**
        **{**
            **ViewBag.Message = "Your application description page.";**

            **return View();**
        **}**

        **public ActionResult Contact()**
        **{**
            **ViewBag.Message = "Your contact page.";**

            **return View();**



