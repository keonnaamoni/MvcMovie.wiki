<h1>Classroom Assignment</h1>

**Which HTTP verb is used to load the Edit form?** Get

**Which HTTP verb is used to store updates?** Post

**Name 4 Razor directives that can help build a form to edit an item in your model.  Describe what each of them do.**

<h3>@model</h3> - may be used to specify a type that will be used for a model property, which can be used to pass data in to the template. It will cause a simple pubic get/set property called Model to be added to the generated class.

<h3>@property</h3> - directive can be used to declare simple public get/set auto properties on the class, without having to use a partial class, a model class or a @functions block. The directive requires two values, the type and the name. Any number of instances of the directive may be used.

<h3>@using</h3> - can be used to import a namespace, i.e. add a using statement to the generated file. Any number of instnces of the directive may be used.

<h3>@inherits</h3> - directive can be used to override the base class of the generated class, and cause the default base class not to be generated. This can be used to reduce code duplicated by sharing a single copy of the base class between multiple templates, or can be used to customize the base class. Only one instance of this directive may be provided.
