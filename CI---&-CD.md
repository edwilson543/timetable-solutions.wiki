<h4>Overview</h4>
<p>The project includes a continuous integration and deployment pipeline implemented using GitHub actions</p>

<h4>Continuous integration</h4>
<ul>
<li>Each push event triggers a full running of the test suite on a GitHub virtual machine</li>
<li>This ensures there are no dependencies outside the git repository, and that the development environment can be exactly replicated, to reproduce the same results</li>
<li>
Running all tests only takes ~ 1 minute (which includes the build stage, on my local machine it only takes 11s on average, with a 98% test coverage), so since my free minutes on GitHub actions are not yet in danger, it's fine using push events as the trigger.
</li>
</ul>

<h4>Continuous deployment</h4>
