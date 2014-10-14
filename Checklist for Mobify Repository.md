<h3>End of week update (10/10/14):</h3>

* <b>mobify.konf</b> file updated last on 10/10/14
  - added changes to <b>student_section.tmpl</b>, and <b>login.tmpl</b> | created <b>student_profile.tmpl</b>.

* <b>style.css</b> updated last on 10/10/14
 - CSS applied to <b>login.tmpl, student_section.tmpl, student_profile.tmpl,</b> and <b>assignments.tmpl</b>

* <b>instructor_home.tmpl</b> updated last on 10/1014 
 - added jquery JS code to add "accordion" function to notifications.

<h3>Mid-Week Update (10/14/14)</h3>

* <b>mobify.konf</b> 
 - selectors for "prepare and present" have been commented out so as not to appear in current version of Mobify design. 
 - "Prepare and Present" link has been removed from <b>instructor_home.tmpl</b> as well as the "Show Finished Class Sections" link.
* <b>instructor_home.tmpl</b>
 - jQuery JS code for "accordion" functionality has been removed due to it causing a conflict with the fly-out menu JS code in <b>_header.tmpl</b>. Will be revisited later.
* <b>_header.tmpl</b>
 - added "View Full Site" link to fly out menu. It now resides in both the fly out menu and in <b>_footer.tmpl</b>.
<h4>Unresolved Items:</h4>
* fly out menu from <b>_header.tmpl</b> does not work in page using <b>assignments.tmpl</b>, yet works fine with all other templates. Have not debugged what issue is as of yet.