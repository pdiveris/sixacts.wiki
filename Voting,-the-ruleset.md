## The ruleset 
* To vote, one needs to be registered and logged in user.
* There are two kinds of "votes", an actual vote and a registration of disapproval in the form of "dislike"
* A user can vote any proposal "up".
* A user can also dislike any proposal.
* A user can later remove their vote, but no one else's. In other words, there are no _negative_ votes as such.
* A use can also remove their registered dislike.
* If there is a record linking a user to a propsal it can have
  * a vote value of 1 or 0
  * a dislike value of 1 or 0
  * when an action is to set both vote and dislike as 0, then the record simply gets removed (completely)
* So, we do not keep a log of approvals/disapprovals in time, we simply register users' vote and dislikes.

  