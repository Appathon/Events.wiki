# Top Item: Sponsors
* Identify Sponsors and what to do with them 
* Adriana and Dazza
* March 30 Update: Based on coordinating call on Friday with the ABA & MIT, ABA will get sponsorship for in-person event and MIT will get sponsorship for online event.  MIT will use term "event supporters" so as not to cause confusion with "sponsors" of Chicago event.  Online site will include thank you page for "event supporters" of online event and also thank "Thomson Reuters" for support of in-person.

# CLE Educational Agreement for ABA
* Dazza to send Joshua updated draft March 30 or 31 reflecting somewhat broader concept of team project. 

# Top Item: Launch Plan
* Update March 30:  Based on call Friday, coordinated event "call for participation" and social media blast planned for this week.  MIT suggests Wednesday so as to tighten up the media language and invitation video, more detailed event flow and publish landing pages for signup to work on a team or be a reviewer.

## Important: Line Up Supported Example Tools:
* Line up list providers of good example tools who are willing to provide tutorial and other info customized for Appathon teams to instal, configure and use the tools for projects.  
* Publish on event website a list of supported tools and individual landing pages for each tool with relevant info and contact information for more support.

## Important: Line Up Prior Example Projects:
* Line up list of existing good example projects (IE: Starting with the examples proposed from Jonathan Askin and NY Legal Hackers' events and other Legal Hackathons);
* For projects licensed as open source and written in a modular, extensible way, highlight ideas and approaches to leverage or extend the project in the context of a good Appathon project;
* Potentially (time permitting) have landing pages for some or all example projects on Appathon event site with more info on the project, contact info, etc.


# Other Action Items:

**List and contact info for each of the organizations and individuals who have thus far agreed to play a role as expert reviewer, provider of tools, to participate and work on a project, to provide a physical venue, etc**

**Content Needed Soon, at High Level: Populate sched.org with initial definite key sessions and shared draft outline the deeper workflow and user experience for teams and activities**

### Splashpage at LegalAppathon.com 
* Page needs a design update to look ok
* Page needs links to the following few other pages: 
### Problems/Ideas Input Form (Google form to solicit key problems and/or ideas for solutions); 
### FAQ Page(s)
One or more covering basics, clustered of filterable by role/point-of-view for:
* "project teams", 
* "event audience", 
* "project reviewers" and
* "project liaisons"
### "Propose a Project" 
Form gathering projects from individuals with project ideas or from teams that already have agreed to work on a project in the Appathon, including fields for:
* Project name, 
* Project description, 
* Check-boxes to indicate which of the Appathon Challenges (aka problems) it solves and/or Ideas (aka solutions) the project intends to address 
### Program Schedule 
* Just embed from Sched.org into that page

### Register for Appathon
* Just embed Eventbrite registration into that page 
* THis is probably fine for now, but need a double check to ensure basic dates and spelling and links etc are correct
* Soon (ok after launch) there should be more info on the ticket types 

### Sched.org Refinement
To add session to Sched need to:   
* Agree on a name for the key phases of this event or at least the name of the period of about a week during which teams are actively working on projects and culminating with the presentation of projects at the final Plenary).  Something like Project Collaboration Period?  Active Hacking?  Teamwork Time?  
* Agree on the types of sessions.  One type is "Happening Online" vs "Physical Venue" and those can be signaled and filtered using the "Venue" field on Sched.  Other types require a little more thinking.  One way to approach is with "Final Project Presentations" (these should be scheduled before the second Plenary and enable longer presentations than time allows for many projects to all present during the plenary session), Plenary Session (for whatever will happen related to the Appathon at the Plenary sessions in Chicago); "Tools You Can Use" session (going over the supported example tools like CommonAccord, QNA Markup, etc); "Project Pitch" (times for people/teams with ideas for solutions to pitch joining to work on their project and this allows recruiting for certain skills and other needed/desired team members)(could also allow solicitation of other sorts of support potentially, such as donated tools or other stuff... not sure of wisdom of that or tax, other consequences); "Project Example" (session to learn about other good example project), "Kick-Off" and "Closing" session to start the online event not too long after joint MIT-ABA announcement and to close the online event including a recap of the Plenary Session not long after the end of the Plenary session (maybe immediately after but not more than a few days after) and also some more instructional or educational sessions for "interview" of people who have a lot of valuable insight and expertise into the problems, solutions, skills, etc relevant to the Appathon.  Time and resource permitting, MIT also has templates that can be customized and used to schedule additional deeper programming like "Panel Discussions" "Hand-On Workshops" and "Brainstorming" sessions.   
* Add key session marking the start of the period of active hacking (basically a "kick-off" session to go through the (by then) final guidance for teams and offering probably allowing an opportunity for any open questions.
* Add the final session we want after the end of the Appathon active team projects phase, like an awards ceremony or something like that - see example form Code the Deal legal hackathon) 
* Write simple FAQ for ABA and MIT people helping out describing how to trigger a new session (using the REST API form that creates corresponding Sched.org session and a webpage for that session using the same session name, description and other relevant information) or show manual process to provision new sessions. 

# LATER-SOON:

### Apply MIT Media Platform Mass-Scale Rating Engine 
* Need to customize and add the scripts enabling large-scale rating on ideas 
* Enable two types of ratings: one for invited "Review Panel" experts to rate projects and a second type for any member of the public who did an Eventbrite registration to rate projects (possibly somewhat different questions and/or criteria for rating)
* Update live-widget for Event web page showing the rating and ensure the ratings can be filtered by the role of the raters (eg: review panel or audience participant) and automatically sorted most to least.  
* [Note for Later: Might want to support further role-based identity attributes if time/resources permit, enabling filters or weighting formula based on the area of expertise or other relevant attribute of raters]
* Dev-Note: Start with the Legal Hackathon Unpanel script and MIT Personal Media Network law school idea engine scripts.

### Updated Google "Page" for Appathon
* Ensure the YouTube integration to a single account and set of playlists operates according to the third version of the Legal Hackathon event design pattern
* Ensure all ABA and MIT (or other?) people who need access to create an onair live hangout and/or to start/stop broadcast have admin right to the Appathon "Page"
* Customize Google Hangout buttons for each of the core functions needed by teams, reviewers and hosts for automated embed into their session content (ie drawing the template and content values from GitHub to populate Sched.org sessions and Webpage with the right buttons).
* Support clearly documented manual process to make a session of any type with no automation in case thing fail and there is no resource available to fix it when needed - so any helper could create a sched session and label it correctly and link it correctly to the session page, create a session page and embed the right hangout button or embed code and past the right session info into the template, and can update or add pages to the right repository for the event site.

### Identify More Participatory Roles 
* Another possible ticket type (and corresponding role, with faq) is for a more open type of "Reviewer" to provide a way for many more people practicing law, judges, professors and others to also participate meaningfully but not as one of the small number of hand-picked "Review Panelist".  
* This more open category could be an escape valve to enable larger numbers (potentially much larger) of expert stakeholders to contribute important and valuable content about the problems and prospects for solutions developed by Appathon projects.  
* Potentially, these users could review projects by getting an email (and/or going to a page) to get a list of assigned projects and corresponding links to the project pages, where all the relevant descriptions (toward the end of the process also embedded youtube presentations) can be found.  
* These "Feedback Panel" members could possibly also be provided a simple way to pose questions to team in a live hangout session and/or via forms with short periods for the team to compose their reply. QNA with "Feedback Panel" members could be optional - especially if there is a large volume of such users and many questions.  
* With a little more developer support, the current flow and functions could be expanded a little more to allow the questions posed by members of a "Feedback Panel" to be rated by other Feedback Panelists, by invited "Review Panelists" and/or by the general viewing audience.  Rating can easily be filtered by the role of the rater and sorted from most to least rating in a dynamic dashboard widget.  
* Finally, with a little more development time, the top rated additional questions could be automatically added to a small list of "mandatory" questions along with those posed by the "Review Panel" thereby using one of the key design patterns of the Personal Media Platform using automated parliamentary and other formal workflows to enable very large scale participatory ideation, deliberation and decision making.  
