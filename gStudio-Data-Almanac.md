# gStudio Data Almanac

This document explains the details of data logging of gstudio platform as of Feb 19, 2018. 

***

## Part 1: Platform data - overview
1. CLIx platform  (https://staging-clix.tiss.edu) is built on gstudio software architecture.
1. gstudio https://github.com/gnowledge/gstudio is a node description framework (NDF).
1. gstudio curriculum/course hierarchy:
Level1: Module
	→ Level2: Unit  ⇒ considered as Group; Enrollment, Progress Report and Assessment are mapped at
		     this level. It is the most important learning entity/node.
		→ Level3: Lesson  
			→ Level4: Activity Page
				→ text
				→ audios
				→ videos
				→ assessments ⇒ offered by Open Assessment Tool external to gstudio
				→ quiz items
				→ interactive tools ⇒ external to gstudio

1. Gstudio facilitates constructionist and collaborative learning and by design offers affordances that can be used to collect explicit user generated artefacts:
1.1 Gallery: learners can, 
1.2 upload files,
1.3 Give rating to files uploaded by other learners
1.4 Provide feedback/comment on files uploaded by other learners
1.5 Upload alternate files, transcripts for audio/video, subtitle for videos
1. 2. Notebook:
1. 2. 1. Write a note
1. 2. 3. Rating
1. 2. 4. Provide feedback/comment on notes written by other learners 

Activity page level interactions:
Feedback/Discuss/Comments
Rating


All these affordance are organised/collated at the Unit level.


***



### Platform Data: gstudio platform data can be categorized into four categories:
Quantitative data
Exported CSVs 
Qualitative data
Collected data details
Quiz data
Will be there in both qualitative and quantitative data.
Benchmark data
Will be there in both qualitative and quantitative data.

## Part 2: Platform data - details
### Quantitative data
At the unit level, CSV files are generated [Link]
In the schools CSVs are generated every hour so that data is preserved despite electricity failures and/or any other unanticipated technical glitch.
Following data is being reflected in the CSV
server_id	
school_name	
school_code	
unit_name	
username	
user_id	
total_lessons	
lessons_completed	
percentage_lessons_completed	
total_activities	
activities_completed	
percentage_activities_completed	
total_quizitems	visited_quizitems	
attempted_quizitems	
unattempted_quizitems	
correct_attempted_quizitems	 
notapplicable_quizitems	
incorrect_attempted_quizitems	
user_files	total_files_viewed_by_user	
other_viewing_my_files	
unique_users_commented_on_user_files	
total_rating_rcvd_on_files	
commented_on_others_files	
cmts_on_user_files	
total_cmnts_by_user	
user_notes	
others_reading_my_notes	
cmts_on_user_notes	
cmnts_rcvd_by_user	
total_notes_read_by_user	
commented_on_others_notes	
total_rating_rcvd_on_notes	
correct_attempted_assessments	
unattempted_assessments	
visited_assessments	
notapplicable_assessments	
incorrect_attempted_assessments	
attempted_assessments	
Total_assessment_items

### Quiz data
Gstudio has three types of quiz items:
Multiple Choice Question - single select
Multiple Choice Question - multiple select
Short answer/descriptive answer
Based on the settings the user input is logged with timestamp
There is no timer or clickstream data collection.
Quiz responses can be downloaded realtime in CSV or PDF by course administrators. Ex: Pre-CLIx Survey and Post-CLIx survey.


### Qualitative data
All the user generated data from the platform affordances explained in #4 above will be available with buddy details and timestamp.


### Benchmark data: gstudio collects humongous amount of data at various node levels using benchmarks. Through data mining various possibilities can be explored.


At this moment, it can be confidently said that the benchmark data can be mined to extract:
Activity page
Number of visits
Timestamp of visits
Activity Type (AssessmentID, Tool-name, mime-type)
What does activity hold for non-textual Activities with details
Number of visits to Group analytics page
Number of visits Progress Report (disabled in 2017-18)
Downloads from gallery/resources
File name
User id (with buddies) 
Timestamp
Possibilities can be explored through deriving/mining the data to infer:
Time spent by a user on Activity page
Sequence of Activity page visit by a user
Langauge of Activity page visited
### Data that is NOT being logged by gstudio platform (because gstudio is not designed to collect it):
Clickstream data
Actions in Video player
Actions in Audio player
Cross-reference to external/integrated components
Unit will hold all the reference of AssessmentsID embedded in the child Activities
An activity page holds the details about type of content (AssessmentID, Tool-name, mime-type)
Open Assessment Tool/OEA player logs data independent of gstudio platform as explained here [Link] 
External tools and interactives log data (usually as json files) based on their design and saves at gstudio configurable endpoint  /data/gstudio_tools_logs/<tool-name> as explained here [Link].
During 2017-18 year except for PoliceQuad no other tools has been configured to log the data.

### Buddy reference
All the collaboratively file uploads in Gallery, comments as Discuss, Feedback and Notebook notes captures buddy details with timestamp.
Tools can fetch the buddy details from cookies and generate json files for every buddy.

## Part 3: gstudio API
http://gstudio-docs.readthedocs.io/en/latest/api.html#gstudio-api
https://testing-clix.tiss.edu/api/v1

## Further details
https://github.com/gnowledge/gstudio
https://github.com/gnowledge/gstudio/blob/master/doc/developer/CounterAnalyticsNotes.md




