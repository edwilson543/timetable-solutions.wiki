<h4>User authentication</h4>
<img src="https://github.com/edwilson543/timetable_scheduling/blob/main/assets/login.png" alt="Screenshot of the login page">
<ul>
    <li>The application is setup such that users can register an account and login etc.</li>
    <li>Users must associate themselves with a school, which is achieved using an access key</li>
</ul>
<hr>

<h4>User dashboard</h4>
<img src="https://github.com/edwilson543/timetable_scheduling/blob/main/assets/navigation_dash.png" alt="Screenshot of the user dashboard">
<p>The dashboard shows the 3 main functionalities that the application has</p>
<ul>
    <li>Uploading data relating to the schools</li>
    <li>Specifying requirements / preferences for generating timetable solutions</li>
    <li>Viewing and downloading the timetables</li>
</ul>
<p>This will at some point include a user-oriented overview of the site and some helpful instructions...</p>
<hr>

<h4>Data upload dashboard</h4>
<p>
The data upload page includes upload input widgets for user to upload all data related to their school (with each row in the table corresponding to a model in the /data layer of 
the application).<br>
</p>
<img src="https://github.com/edwilson543/timetable_scheduling/blob/main/assets/data_upload_partial_1.png" alt="Screenshot of partially completed data upload page">
<ul>
<li>
The rows are colour co-ordinated to indicate the status of each upload
</li>
<li>
The widgets rendered in each row depend on the completion status - the users can either upload a new file, or reset their existing upload.
</li>
<li>
Users can always download example files to see what data is required for each upload field
</li>
<li>
Certain uploads depend on other uploads being complete, and so are disabled until then (due
to foreign key and many-to-many relationships)
</li>
</ul>
<img src="https://github.com/edwilson543/timetable_scheduling/blob/main/assets/data_upload_partial_2.png" alt="Screenshot of partially completed data upload page">
<ul>
<li>
When a file is successfully uploaded, the user receives a success flash message.
</li>
<li>
We also se that there are now no disable uploads, versus the prior image.
</li>
</ul>
<hr>

<h4>Timetable solutions creation</h4>
<img src="https://github.com/edwilson543/timetable_scheduling/blob/main/assets/create_timetables.png" alt="Screenshot of create timetable form">
<ul>
<li>Users are given a straight-forward form to fill in, to specify their requirements for the timetables that will be generated</li>
</li>
A key offering is to offer a dropdown of when free periods are most useful to have, and in what proportion, rather than just producing any old solution for when the timetables should happen
</li>
</ul>
<hr>

<h4>Timetable viewing dashboard</h4>
<img src="https://github.com/edwilson543/timetable_scheduling/blob/main/assets/selection_dash.png" alt="Screenshot of selection dash">
<ul>
    <li>Users can navigate to the solutions found for all pupil / teacher timetables from the 'selection dashboard'</li>
</ul>
<hr>

<h4>Pupil navigator</h4>
<img src="https://github.com/edwilson543/timetable_scheduling/blob/main/assets/pupil_navigator_collapsed.png" alt="Screenshot of the pupil navigator (collapsed)">
<ul>
    <li>Pupils are indexed by their year group</li>
</ul>

<img src="https://github.com/edwilson543/timetable_scheduling/blob/main/assets/pupil_navigator_expanded.png" alt="Screenshot of the pupil navigator (expanded)">
<ul>
    <li>The list of pupils within each year group can be expanded out</li>
</ul>
<hr>

<h4>Pupil timetable view</h4>
<img src="https://github.com/edwilson543/timetable_scheduling/blob/main/assets/pupil_timetable.png" alt="Screenshot of a pupil's timetable">
<ul>Timetables can be downloaded as a csv file
    <li>Subjects are colour coordinated</li>
</ul>
<hr>

<h4>Teacher navigator</h4>
<img src="https://github.com/edwilson543/timetable_scheduling/blob/main/assets/teacher_navigator_expanded.png" alt="Screenshot of the teacher navigator">
<ul>
    <li>Teachers are indexed by their surname</li>
    <li>Teachers within a surname letter can be expanded out</li>
</ul>
<hr>