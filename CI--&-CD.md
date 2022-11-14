<h4>Overview</h4>
<p>The project includes a continuous integration and deployment pipeline implemented using GitHub actions</p>
<hr>

<h4>Continuous integration</h4>
<ul>
<li>Each push event triggers a full running of the test suite on a GitHub virtual machine</li>
<li>This ensures there are no dependencies outside the git repository, and that the development environment can be exactly replicated, to reproduce the same results</li>
<li>
Running all tests only takes ~ 1 minute (which includes the build stage, on my local machine it only takes 11s on average, with a 98% test coverage), so since my free minutes on GitHub actions are not yet in danger, it's fine using push events as the trigger.
</li>
</ul>
<hr>

<h4>Continuous deployment</h4>
<p>
This project is deployed at <a href="https://timetable-solutions.com">timetable-solutions.com</a>, thanks to Digital Ocean.
Any push to main (only possible via a successful merge request) will run the full test suite and then, if successful, deploy automatically.<br>
This is orchestrated using a GitHub workflow, which can be seen at:
<a href= "https://github.com/edwilson543/timetable_scheduling/blob/main/.github/workflows/continuous_deployment.yml">
.github/workflows/continuous_deployment.yml
</a>.<br>
The process is as follows:
</p>
<ol>
<li>A feature branch is merged into <code>main</code></li>
<li>The test suite is run (the CI testing workflow)</li>
<li>Once successful, the build job starts:
<ol>
<li>Docker images are built for the project and the nginx configuration</li>
<li>These are pushed to Docker Hub</li>
</ol></li>
<li>The deployment job then:
<ol>
<li>SSHes into the Digital Ocean droplet (which has docker pre-installed)</li>
<li>Pulls the docker images from Docker Hub</li>
<li>Spins up some docker containers from the images</li>
</ol></li>
</ol>
<hr>
