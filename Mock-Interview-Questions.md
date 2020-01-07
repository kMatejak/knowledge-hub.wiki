# Mock Interview Questions
by Anonymous Scribe of the Codecool, for Python Heroes,  
for their shiny future and their childs with good MRO,  
for the golden pot on the better other side of the rainbow,  
for the God sake bless him Eric [Idle](https://docs.python.org/3/library/idle.html) and his Python's songs

## Junior Python Web Dev

#### GENERAL PYTHON
* Programming paradigms
* Strong, weak, static, dynamic typing
* Duck typing
* What is monkey patching and is it ever a good idea?
* Stack, call stack, stack overflow
* What is GIL in Python language?
* Explain how can you make a Python Script executable on Unix?
* What is the process of compilation and linking in Python?
* How is memory managed in Python?
* How is multithreading achieved in Python?

#### PYTHON RULES
* Clean code
* What is PEP8
* What are docstrings / documentation strings
* What is module and package in Python?
* What does the `__init__.py` file do?
* What does `if __name__ == "__main__"` do?
* How do absolute and relative imports work?
* Why shouldn't you use `import *`
* What is a circular import? How does Python handle circular dependencies?
* How can you share global variables across modules?
* What is tail recursion and why Python doesn't have it?
* What is namespace in Python?
* What is variable shadowing? (context: variable scope)
* What is the lifetime of variables?
* What is pickling and unpickling?

#### FUNCTIONS
* How are arguments passed by value or by reference?
* What are the main parts of a function?
* What is a function call or a callable object in Python?
* What are different types of arguments in Python?
* Is it mandatory for a Python function to return a value?
* What happens when you try to assign the result of a function which has no return statement to a variable in Python?
* Does the order of the function definitions matter in Python? Why?
* Why shouldn't you use a mutable object as default parameter (`def foo(x, y=[]):`)
* What are generators in Python?
* What are Closures in Python?
* What are Python decorators?
* What is lambda in Python?
* Why lambda forms in python does not have statements?
* How to store a function in a variable in Python?
* Why traditional "functional programming" (map, reduce, filter) is discouraged in Python?
* What does this mean: `*args`, `**kwargs`? And why would we use it?

#### DATA STRUCTURES
* Mutable and immutable in Python
* What is the difference between an Iterator and Iterable?
* Name 4 iterable types in Python
* What is the purpose of a list data structure? Name some methods of it
* Is Python list a linked list?
* What can happen if you try to delete/drop/add an item from a List, while you are iterating over it in Python?
* What type of elements can a list contain in Python?
* What arithmetic operators (`+`,`*`,`-`,`/`) can be used on lists in Python? What do they do?
* What is a set?
* What is the purpose and methods of a dictionary/map data structure?
* Are dictionaries ordered in Python?
* What are tuples?
* Is a string immutable or mutable in Python?
* What does the `+` operator mean when used with strings in Python?
* Different types of string literals
* Explain difference between "bytes" and "str" in Python
* What is the difference between deep and shallow copy?
* What are negative indexes and why are they used?
* What is Dict and List comprehensions are?
* What is the difference between list/set/dictionary comprehension and a generator expression in Python?
* What kind of objects can you store in a set, or use as dictionary keys? Why?
* Can you change a list that is inside a tuple? Why?
* What does unpacking mean in Python?

#### BUILT-INS
* What are the built-in types available in Python?
* What is pass in Python?
* What is the difference between range & xrange?
* What is the use of `//` operator in Python?
* What does the continue do in Python?
* What is the difference between pass and continue in Python?
* Does Python have a Main() method?
* What is the purpose of `end` in Python?
* How can you customize sorting
* What is slicing?
* What is operator overloading in Python?
* What does the `global` keyword do?
* What is the use of `globals()` function in Python?
* What is the purpose of `id()` function in Python?
* What is the usage of `help()` and `dir()` function in Python?
* What means dunder or magic methods in Python?

#### CONTROL FLOW
* How can the ternary operators be used in python?
* What does `with` statement do in Python?
* What is conditional expression in Python?
* What are chained comparisons `a <= b < c`
* What does `try...else` and `for...else` do?
* What objects can you compare in Python?
* How to achieve a switch-case-like structure in Python?
* What is type – hinting?

#### ERROR HANDLING
* What is exception handling?
* Basic of exceptions handling in Python
* What error can occur, when an array does not have an element on the requested index?
* Why should we catch special exception types?

#### OBJECT-ORIENTED PYTHON
* How Method Resolution Order in Python works?
* Basic concept of OOP in Python
* What is a class?
* What is an object?
* What is a constructor?
* Do we require parameter for constructors?
* Static methods in Python
* Overriding in Python
* Overloading in Python
* What does the `self` keyword do?
* Explain how properties work `(@property, getter, setter)`
* Explain super keyword, both in standard form `(super(class, self).bla())` and in short form `(super().bla())`
* Difference between `__init__` and `__new__`
* Difference between class attributes and instance attributes

#### DEBUGGING
* What techniques can you use while debugging a program in Python?
* What does step over, step into and step out mean while using the debugger?
* How can you start to debug a program from a certain line using the debugger?

#### TESTING
* What are unit test, integration test, system test, regression test, acceptance test? What is the major difference between these?
* What is the difference between functional and non-functional testing?
* What is code coverage? Why is it used? How you can measure?
* What does mocking mean? How would you do it 'manually' (i. e. without using any fancy framework)?
* What is the difference between stub and mock?
* What is a test case? What is an assertion? Give examples
* What is TDD? What are the benefits?
* What are the unit testing best practices? (eg. how many assertion should a test case contain?)
* What is continuous integration? Why is CI important?
* Why are tests important in the CI workflow?
* What is Continuous Delivery?
* What is Continuous Deployment?
* What is DevOps?

#### ARCHITECTURE
* What layers can you name in a simple web application?
* What is n-tier (or multi-tier) architecture?
* What are microservices? Advantages and disadvantages?
* What is Separation of Concerns?
* What is a layered design and why is it important in enterprise applications?
* What is Dependency Injection?
* What is the DAO pattern? When and how to implement?
* What is SOA? When to use?
* What is singleton, factory, prototype?
* What is MVC?
* What kind of design patterns do you know? Bring at least 3 examples.
* What kind of software-lifecycle models do you know?
* What is a UML diagram? What kind of diagram types do you know?
* What is a UML class diagram? What are the typical elements?

#### ALGORITHMS
* What is Big O complexity? Explain time and space complexity!
* What is the difference between stack and queue data structure?
* What is bubble sort? Describe the main logic of this sorting algorithm.
* Explain the process of finding the maximum and minimum value in a list of numbers!
* Explain the process of calculating the average value in an array of numbers!
* Explain the process of calculating the average value in a linked list of numbers!
* What is recursion?
* Write a recursive function which calculates the Fibonacci numbers!
* What is a graph? What are simple graphs? What are directed graphs? What are weighted graphs?
* What are trees? What are binary trees? What are binary search trees?
* What is quick sort? Describe the main logic of this sorting algorithm.
* How can you store graphs in programs? What are the advantages/disadvantages per each?
* What are graph traversal algorithms? What is BFS, how does it work? What is DFS, how does it work?
* What is linked list?

#### VERSION CONTROL
* What type of branching strategy would you use?
* What would you do if you find a bug on the production code (master branch)?
* How can you move changes from one branch to another in GIT?
* How does a VCS help with code reviews?
* What is your favorite git command? Why?
* What does remote/local mean in Git?

#### DEV OPS
* Why is it good to use a package manager software?
* Why is it good to use a virtual environment for a project?

#### NETWORK AND SECURITY
* What is HTTP?
* What kind of HTTP status codes do you know?
* How does an HTTP Request look like? What are the most relevant HTTP header fields?
* How does an HTTP Response look like? What are the most relevant HTTP header fields?
* What is TCP/IP? What layers does it define, what are they responsible for?
* What’s the difference between TCP and UDP?
* What is DNS? How does it work?
* What is a web server?
* Explain the client-server architecture.
* What is a API?
* What is REST API?
* What is JSON? When to use?
* What would you use a session for?
* What would you use a cookie for?
* What is OAuth2?
* What is Basic Authentication?
* What is CORS, why it’s needed in browsers?
* How can you initialize a CSRF attack?
* What is JWT used for? Where to store it on client side?
* What is XSS? How to protect an application against it?
* What is HTTPS?
* What is encryption and decryption?
* What is hashing?
* What is the difference between encryption and hashing? When would you use which?
* What encryption methods do you know?
* What hashing methods do you know?
* How to properly store passwords?

#### SOFTWARE DEVELOPMENT METHODOLOGIES
* Software Development Methodologies
* What kind of software development methodologies do you know? What are the main features of these?
* What are the SCRUM roles?
* What are the SCRUM ceremonies?
* What are the SCRUM artifacts?
* What is the main goal of a retrospective meeting?
* Explain, when would you recommend to use the waterfall methodology?
* What does "fail fast" mean in terms of exception handling? Why is it a good practice?
* What is the main goal of a retrospective meeting?

#### DATABASE
* What is DBMS?
* What is RDBMS?
* What is SQL?
* What is a Database?
* What are tables and Fields?
* What is a primary key?
* What is a unique key?
* What is a foreign key?
* What is a View?
* What is a relationship and what are they?
* What is a query?
* What is subquery?
* What is a stored procedure?
* What is a trigger?
* What is Auto Increment?
* What is user defined functions?
* What is a dead-lock in databases? How to avoid?
* What is a two-phase commit? Bring an example how to use?
* What is an ORM? What are the benefits, when to use?
* What is the difference between DELETE, DROP and TRUNCATE commands?
* What is collation?
* What is Union, minus and Interact commands?
* What is an ALIAS command?
* What are aggregate and scalar functions?
* Which operator is used in query for pattern matching?
* What is SQL injection? How to protect an application against it?
* How the CASE condition works in SQL?
* When do you use the DISTINCT keyword in SQL?
* What are aggregate functions in SQL? Give 3 examples.
* What kind of JOIN types do you know in SQL? Could you give examples?
* What are the constraints in sql?
* What is a cursor in SQL? Why would you use one?
* What are database indexes? When to use?
* What are database transactions? When to use?
* What kind of database relations do you know? How to define them?
* You have a table with an “address” field which contains data like “3525, Miskolc, Régiposta 9.” (postcode, city, street name and address). How would you query all records related to Miskolc?
* How would you keep track of what kind of data has changed after an UPDATE or DELETE operation in a table?
* How can you connect your application to a database server? What are the possible ways?
* What do you know about database normalization?

#### DJANGO
* Explain what is Django?
* Mention what are the features available in Django?
* Architecture of Django
* Why Django should be used for web-development?
* Explain how you can create a project in Django?
* Explain how you can set up the Database in Django?
* Explain how you can setup static files in Django?
* What does the Django templates consists of?
* How does Django Templating work?
* What is Jinja Templating?
* Explain the migration in Django and how you can do in SQL?
* Explain the importance of settings.py file and what data/ settings it contains.
* What is a Model in Django and what is the Model class?
* Give an example how you can write a VIEW in Django?
* What are View functions?
* List some ways by which we can add our View to urls.py file?
* How can we extract the data from the request/ URL and pass the same to the View function?
* Why Django uses regular expressions to define URLs? Is it necessary to use them?
* What happens when a typical Django website gets a request? Explain.
* Why permanent redirecting is not a good option?
* What is Django ORM?
* What is Django Admin Interface?
* Is Django’s Admin Interface customizable? If yes, then how?
* Explain user authentication in Django?
* Explain the use of session framework in Django?
* What is Django Rest Framework (DRF)?
* Difference between AJAX and REST?
* What are serializers?
* What are viewsets?
