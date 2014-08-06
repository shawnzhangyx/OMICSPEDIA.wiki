site navigation: could have a sitemap that displays the core frameworks, explains the community rules.

+--------------+
Core framework:

## wiki:

### wiki text: 
* Version control is important. Need to find a good DIFF algorithm and display. (google-diff-match-patch?)
* Use markdown right now. Should be able to support more markups, for example: 
  * equations.
  * scholarly citation. 
  * think of more broad things that markdown may not cover. 

### function:
* wiki entries can have a tree structure
* allow a maximum number of edits for each user every 24-hrs.
* will show the contributions from users just like in github. (+/- number of lines)
* Allow comments (suggestions, content request) on wiki; and if comments are addressed, will be closed by moderators.
* should come up with a method to measure the completeness of the wiki page; differentiate the well-developed and poorly-developed wiki page so that it is transparent to readers. Reader could ask specific questions to put in the wiki. Invite interested users to contribute to pooly-developed wiki. How to measure completeness?
  * Reader's vote?
  * Automatic detection: number of citations/per sentence;
* who is allowed a edit the wiki?
  * everyone?
  * experienced users?
  * users that registered with a public identity?
* How citations should work in wiki?
  * Should avoid bias in citing certain material
  * Cite earliest mention?
  * avoid citing too many review paper?
  * Areas in debate should present supporting citation of both.

### miscellaneous:
* has a part that introduce the public data repositories.


Q&D&A&R (Questions; Discussion; Answer; Recommendation):

	* can post things other than a question, things you find inspiring, interesting, and wanted to share and discuss with other people: recommendation for reading; discussion of a recent publication;
	* Should be able to flag duplicated questions.

		* can do it in three ways: (1) through community effort. (2) provide a relatedness search to show related question when users are about to ask one. (prevention) (3) using some learning methods to discover duplicates and remove after the question.


Software database:

	* Link to tasks described in wiki
	* Link to questions asked about this software
	* Each software can be associated with multiple functional tags. (ChIP-Seq->peak-calling, ChIP-Seq->differential binding, ChIP-Seq->replicates, ChIP-Seq->enrichment testing)
	* each software has its own wiki page
	* Users can vote up the software they've used and liked; and vote down / complaint (maybe; will this be abused?) if they had some issue with it. Complaints can break up into categories:

		* Difficulty in installation; too many bugs and not maintained; results unsatisfactory compared to other software tried.
		* This could benefit software developer who intend to improve their software, and users to choose to use software that is well maintained.

	* Required field

		* time of the latest release
		* maintained?
		* programing language
		* supported operating system
		* Minimum/Recommended Memory
		* Estimated running time

	* Comparisons of performances between softwares on a certain task; can refer to benchmarks in published results; maybe in a separate section in wiki. Will guide user to choose between software.
	* Dilemma: Shopping list question - questions about which tool, library, product or resource you should use are not very good because they quickly become obsolete and often are just about the preferences of the answerer. To keep our software recommendations working over time, we should have a more comprehensive strategy other than simply counting the number of votes for each software. Thoughts?
	* 
		* A weighted vote that values recent votes more than older votes.
		* can classify software into three categories according to votes: (1) obsolete: most votes comes from past. (2) stable: votes accumulate evenly over time (3) trending: new software that get most votes recently. 


+-----------------+
Major components:

User profile (innitiative for users to contribute to the community):

	* Can support external login through ResearchGate, LinkedIn, etc. Users can also register with nicknames if they want privacy.
	* Account would accumulate points for asking questions, answering questions, writing wiki.
	* Can follow other people and see their posts (if they want their profile to be transparent.)
	* Users could choose to post a question anonymously (somehow they want to keep it confidential, like sensitive data).
	* Bounty System: users can put their points on questions that they'd like to get an answer.
	* Moderators: deal with disputes, spasms, duplicates, tag structures.
	* Users of different levels of points can have different privileges.

Tag system:

	* automatic completion when users are typing a tag.
	* let users create new tags. tags with low frequencies over time would need to be removed (or substituted by existing tags).
	* New tags can have a different color before it is approved (reach a significant number?)
	* tags can have special categories (reserved tags), like the ones that belongs to a wiki entry ( e.g. ChIP-Seq, RNA-Seq. ), a program (e.g. MACS, cufflinks, ); special categories can be colored.
	* some reserved tags can have tree structure?

		* -- ChIP-Seq
		* |
		* ------ quality checks


Vote system:

	* which to vote?

		* Q&A&D&R, wiki (usefulness)

	* Users could see what you've voted and have

Text Editor:

	* Can use some text editors for posts and wiki, code repository(EditArea)
	* CKEditor?

System discussion panel (user feedbacks):
 - tag ambiguity.
 - suggestions for new functionality.