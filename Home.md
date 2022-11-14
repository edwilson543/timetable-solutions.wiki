<h4>About</h4>
<p>
This is a work in progress project to provide a timetabling service for schools, 
implemented using django and deployed at
<a href="https://timetable-solutions.com">timetable-solutions.com</a>
</p>
<hr>

<h4>
Core functionality
</h4>
<ol>
    <li>Create an account and register a school with the site</li>
    <li>Upload teacher, pupil and classroom data</li>
    <li>Upload the classes that must take place, for how many periods and double periods per week,
        as well as any classes that must take place at a certain time</li>
    <li>Set preferences for the timetables that will be generated (e.g. when the best times for free periods are)</li>
    <li>View and download the pupil and teacher timetables (eventually email these out too)</li>
</ol>
<hr>

<h4>Tech stack</h4>
<ul>
    <li>Django for the web application backend logic</li>
    <li>PuLP for linear programming (a third-party python package) with COIN API configured as the solver,
    to generate the timetable solutions</li>
    <li>Django templates and external css for the frontend</li>
    <li>Pytest-django for running the test suite</li>
    <li>Continuous integration with GitHub actions; running the test suite on git pushes and pull requests </li>
    <li>Continuous deployment with GitHub actions, Docker and Docker Hub, to Digital Ocean</li>
    <li>In production, a PostgreSQL database is used, and for development a SQLite3 database</li>
    <li>In production, gunicorn is used as the application server, and nginx as the web server</li>
</ul>
<hr>