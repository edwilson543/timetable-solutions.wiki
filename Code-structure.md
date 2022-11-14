<h4>Overview</h4>
<p>
The core django project lives within the repository at /timetable_solutions. The code is split into distinct 'layers', each with their own distinct responsibilities. In this respect, the project deviates somewhat from the 're-usable app' structure outlined in the Django docs.
Cheers to <a href="https://www.jamesbeith.co.uk/blog/how-to-structure-django-projects/">this blog post</a> for the structure recommendation, which has massively helped.
</p>
<hr>

<h4>Data</h4>
<ul>
<li>This is a single django app defining ALL models used throughout the project as well as all fixtures and migrations</li>
<li>Each model is defined in its own module and then imported into models/__init__.py to create a uniform input layer</li>
<li>The models define methods relating to their lifecycle (create / mutate / delete, as relevant), as well as some lightweight methods and properties. No significant logic is defined on the models themselves.</li>
<li>A custom model manager is implemented for each model, which encapsulates all filter operations</li>
</ul>
<hr>

<h4>Domain</h4>
<ul>
<li>This defines all logic used by the application, which includes:</li>
<ol>
<li>The linear programming problem formulation, used to generate timetable solutions</li>
<li>The processing of user uploaded data, which the site needs to be aware of (e.g. pupils, teachers, etc.)</li>
<li>Gathering pupil / teacher timetables in a re-usable data format</li>
<li>Other minor logic tasks (e.g. producing summary stats on different sets of timetable solutions)</li>
</ol>
</ul>
<hr>

<h4>Interfaces</h4>
<ul>
<li>Contain the django apps relating to the frontend (i.e. handling HTTP requests and returning HTTP responses)</li>
<li>Each app contains a views, forms, templates, css and other static files</li>
<li>Also includes a REST API that could eventually be used by technical users to e.g. configure their own solver for the site</li>
</ul>
<hr>

<h4>Tests</h4>
<ul>
<li>The project is underpinned by an extensive test suite, with 98% test coverage</li>
<li>These all live in tests/ (rather than being located within each django app, as suggested by <code>python manage.py startapp</code>)</li>
<li>The test runner used is pytest-django</li>
</ul>
<hr>