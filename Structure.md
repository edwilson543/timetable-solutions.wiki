<h2>Project structure</h2>
The project is split into the following components:
<h4>Data</h4>
- This is a django app defining ALL models used throughout the project as well as all fixtures and migrations
- Each model is defined in its own module and then imported into models/__init__.py
<h4>Domain</h4>
- This defines logic used by the application e.g. processing user specified timetable requirements
- The <b>solver</b> is also implemented here. Note however that the solver subdirectory has been intentionally designed such that it could
live in an entirely separate repository (i.e. is completely independent in its implementation from the rest of the 
project, only using a REST API to load data rather than just calling the data layer directly. This is evidently 
pointless and sub-optimal, but I wanted to have a go at implementing and using a REST API using the django rest
framework - see: interfaces/api_to_solver.
<h4>Interfaces</h4>
- Contain django apps relating to different parts of the user interface
- Each app contains a mixture of views, forms, templates, css and other static files
<h4>Tests</h4>
- These all live in tests/ rather than being located within each app
- The test runner used is pytest-django
<hr>