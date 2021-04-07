# UI Specs/Feature Requirements

### The **primary users** of the application are **beginner/student programmers**.
<ol>
    <li>The <b>primary feature</b> that these users may access/the primary feature of the
        application as a whole is that of <b>code translation</b>.</li>
    <ol type="a">
        <li>The users should be able to enter a function to translate, and select the 
            source and target languages.</li>
        <ol type="i">
            <li>
                We will only focus on providing support for <b>standard functions</b>
                <i>and perhaps keywords</i> for the duration of this (Spring 2021) semester. 
                <i>This may change in the future, though.</i>
            </li>
            <li>
                We will only focus on providing support for Java, Python, and C for the
                duration of this (Spring 2021) semester. <i>Support for additional languages
                (such as JavaScript) will be augmented at a later date.</i>
            </li>
        </ol>
        <li>For more information on this feature, see <a href="Home.md">Project Proposal</a>.</li>
    </ol>
    <li>These users should also be able to <b>submit new translations</b>.</li>
    <ol type="a">
        <li>Users should be able to/have the option to submit new translations when:</li>
        <ol type="i">
            <li>Whenever they want, if they just feel like contributing. (It probably makes 
                the most sense to have this be on a separate webpage, but maybe not.)</li>
            <li>When no translation results are returned by the application.</li>
            <li>When/after reporting an incorrect translation (see bullet #c.i.1).</li>
        </ol>
        <li>These submissions will eventually be reviewed by an application admin.</li>
    </ol>
    <li>These users should also be able to <b>report translations</b>.</li>
    <ol type="a">
        <li>Reporting should/may occur when:</li>
        <ol type="i">
            <li>The application displays an incorrect or outdated translation. Under this 
                circumstance, the user should also have the option to submit a new translation 
                for review (see bullet #b.i.3), or to just return to the home page.</li>
            <li>The application displays an inappropriate response.</li>
        </ol>
    </ol>
</ol>

### The **secondary users** of this application are **application administrators**.
<ol>
    <li>Application administrators should be able to <b>log-in</b> to access the <b>admin view(s)/page(s)</b>.</li>
    <li>Application admins should be able to <b>view all submitted translations that are up for review</b> from within the application.</li>
    <ol type="a">
        <li>They should also be able to <b>verify or reject</b> submissions from within the application, ideally on that same page.</li>
        <li>Regular users <i>should not</i> be able to view submitted translations that are up for review.</li>
    </ol>
    <li>Otherwise, these users should be able to access/view everything that the primary users can.</li>
</ol>

### All users should be able to access a **contact info/project info** webpage.
<ol>
    <li>This webpage should provide information about the project (such as the repository link), and contact info or an input field for users to submit additional feedback. </li>
</ol>





