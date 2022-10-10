The project is split into the following components:

<h4>Data</h4>
<ul>
<li>- This is a django app defining ALL models used throughout the project as well as all fixtures and migrations</li>
<li>- Each model is defined in its own module and then imported into models/__init__.py</li>
</ul>
<h4>Domain</h4>
<ul>
<li>- This defines logic used by the application e.g. processing user specified timetable requirements</li>
<li>- The <b>solver</b> is also implemented here.</li>
</ul>
<h4>Interfaces</h4>
<ul>
<li>- Contain django apps relating to different parts of the user interface</li>
<li>- Each app contains a mixture of views, forms, templates, css and other static files</li>
<li>- Also includes a REST API that could be used to e.g. configure different solver structures</li>
</ul>
<h4>Tests</h4>
<ul>
<li>- These all live in tests/ rather than being located within each app</li>
<li>- The test runner used is pytest-django</li>
<hr>