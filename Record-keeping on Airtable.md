*PTPBio* stores records about the status of each submission in a private, editors-only "base" (database) called "Submissions" on the web-app Airtable. It works roughly like a shared spreadsheet, except that (a) each row is a record with a unique label, and (b) it's easy to link records to one another and to calculate using those links. For example, adding a reviewer to a submission record automatically adds that submission to the reviewer's record, and then when that review processes completes, the reviewer's record automatically imports the date that process completed.

The Airtable base should always present the most up-to-date information about a submission. So, editors should update it quickly when there's an update and only update it when the work is actually done (rather than intended).

Airtable itself may be used in a browser or perhaps more conveniently as a local application ([download page](https://www.airtable.com/downloads)). It requires an internet connection.

## Submissions tab (main view)

The main fields for each submission on Airtable are:

* **Label**: The Label is the unique identifier for each manuscript. It normally consists of the first author's last name, then a hyphen, then the first substantive word of the title, like "Darwin-Origin." The Label is also the name of the Slack channel for that submission. It is title-cased/capitalized everywhere except Slack, which forces lower-case. (Our scripts and automations depend on the label being consistent everywhere else.)

* **Author**: The Author field contains the full comma-separated author string, as it might appear at the top of the article.

* **Title**: This is the submission's full title, ideally title-cased, including any subtitle.

* **Manuscript**: The Manuscript field houses attachments, especially the submitted manuscript. The manuscript as it appears here should be (a) a PDF, that is (b) anonymized, such that it can shared with reviewers, (c) with the filename "Submission-<title part of the Label>.pdf" (like "Submission-Origin.pdf"). This field may also contain the other documents accompanying the submission, ideally as PDFs, like an author's replies to reviewers, referee reports from previous rounds of review at PTPBio, and supplementary appendices or data-sets.

* **Submitted**: This is the date *PTPBio* received the manuscript, in YYYY-MM-DD format.

* **Status**: The manuscript's current review status, selected from a drop-down menu. The possible values are: 
  - **received** (not yet decided whether it will go out for review),


  - **asking** (reviewers are being recruited),
  - **under review** (reviewers have all accepted),
  - **deciding** (reviews have been returned and the editors need to decide),
  - **editorial reject**,
  - **reject after review**,
  - **reject without prejudice** (the manuscript is not acceptable, but the editors want to flag that that would be willing to consider a completely different manuscript from the author on the same topic),
  - **r&r** (the editors have invited the author to resubmit if specified revisions are made),
  - **resubmitted** (a manuscript that was r&r or conditional accept has been received with changes),
  - **conditional accept** (the editors have communicated *PTPBio* will accept the article if specific changes are made, typically without external review),
  - **accept**,
  - **withdrawn** (the author withdrew the submission), and 
  - **frozen** (the editors paused or stopped the review process).

  | Value | Meaning |
  |-----------|-----------|
  | received     | not yet decided whether it will go out for review     |
  |  **asking** | reviewers are being recruited | 
	|  **under review** | reviewers have all accepted | 
	|  **deciding** | reviews have been returned and the editors need to decide | 
	|  **editorial reject**,
	|  **reject after review**,
	|  **reject without prejudice** | the manuscript is not acceptable, but the editors want to flag that that would be willing to consider a completely different manuscript from the author on the same topic | 
	|  **r&r** | the editors have invited the author to resubmit if specified revisions are made | 
	|  **resubmitted** | a manuscript that was r&r or conditional accept has been received with changes | 
	|  **conditional accept** | the editors have communicated *PTPBio* will accept the article if specific changes are made, typically without external review |
	|  **accept**,
	|  **withdrawn** | the author withdrew the submission | 
	|  **frozen** | the editors paused or stopped the review process |


* **Weeks**: This field, calculated from the Submitted date, displays how many weeks it has been since *PTPBio* received the manuscript. This serves mainly to offer this information at a glance, but on the main view of the Submissions base, the **active** submissions** are also sorted by this field, from most to fewest weeks since receipt. In other words, the oldest submissions are at the top of the page.

* **Reviewers**: These are the names of reviewers who have agreed to review. Each name that appears here also appears on the list of reviewers under the Reviewers tab. To add a new reviewer, click on the cell, click on the cell and start typing a name or click the "+" button. If the reviewer is already on the list, select the name from the list, thereby linking the Submission to that reviewer. If the reviewer is not already on the list, click "+ Add new record," and add just the reviewer's name and the email address they use for correspondence with the journal. If it's useful, notes about the reviewer (rather than about a specific review process) may also be added here to the **Note** field.

* **Notes**: This is editors managing a review process or recruiting reviewers can keep track of who has been asked to review, who has agreed, and any other notes, like if the first author is not the corresponding author. A useful, standard format to use for these notes is a comma separated list of names with the history and status in parentheses, like:
  
  > Jane Goodall (asked Jun 1, again Jun 8, no reply), David Attenborough (asked Jun 1, agreed Jun 2, completed Jul 27), Rachel Carson (asked Jun 7, agreed Jun 10 for Aug 1, nudged Aug 5, completed Aug 10)

* **Corresponding email**: This is the email address of the submission's corresponding author.

* **Notes from authors**: These are notes to editors that arrived with submission. They are automatically sent to Slack when a submission's Slack channel is created.

* **Previously**: If there was a previous submission connected to this record, this contains a link to it. For example, for a revise and resubmit decision, we will often begin a new round of review, sometimes with different reviewers. Specifically, this field links to another submission record corresponding to the most recent previous version of a submission.

* **Send to Slack**: This is a checkbox to be clicked only once a corresponding Slack channel has been created with the same name as the submission Label. It exists to launch an automation that sends a summary of information from this Airtable record to the Slack channel. Don't unclick it, please.

* **Decision date**: The Decision date is the date we communicated the decision to the author(s) in YYYY-MM-DD format.

There are some other data fields after this that either help with calculating other fields or are experimental.

## Reviewers tab

This list contains all the reviewers for *PTPBio* and also *P&TB* (up to 2017). It can also list those who have offered to review but haven't yet. The useful fields on this tab are:

* **Email**: The reviewer's preferred email address for journal correspondence.

* **Last assignment**: This is an automatically-calculated date (in YYYY-MM-DD format) for the most recent review process this reviewer participated in. The date is automatically pulled from the Decision date for the most recent review process for which this reviewer appears in the Reviewers field. If the most recent review was before 2017, the date instead comes from a column (Imported date) that was copied over from *P&TB*'s now-inactive Google Sheet.

* **Volunteers**: If someone hasn't reviewed, but volunteers to (or *has* reviewed but volunteers for more), we can check this box to flag that.

* **Problem**: If there is a problem with a reviewer, like that they said they are no longer reviewing for journals, or they never replied to emails, or they went silent, we can check this box to flag that. It might also help to add something in the adjacent "Note" field.

* **Note**: These are any notes we have about this reviewer in general, as opposed to specific review processes.

## Editors tab

By pulling information from the Submissions records themselves, this tab keeps track of which and how many review processes each editor has handled and assisted with. 

## Book reviews tab 

PTPBio keeps records for book reviews separate from regular submissions. This tab is structured a lot like the main Submissions tab. But it also contains:

* **Agreed**: The date a reviewer agreed to write an essay book-review.

* **Sent**: The date the publisher (or whoever else) sent the book to the reviewer — so,  approximately a start date for the review.