NB: Mostly written up
* Load latest 100 items of modqueue
* Scan for posts that meet all of the following:
  - No flair
  - Not approved
  - <5 comments
  - No comment from a mod
  - No reports
  - >1 hour old
* Leave a distinguished comment
* Save link ID to database
* Clean-up links from database when any of the following are met:
  - Flaired
  - Approved/Removed/Spammed/Deleted
* For cleaned-up links, remove comments from /u/AskScienceModerator containing "flair"