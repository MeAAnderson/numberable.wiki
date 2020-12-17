User boots up the site
- Is automatically generated an identity
- Is prompted to enter their name
- Is automatically joined to the current master session
Admin starts the game by switching from Question -1 to Question 0
Users receive current question and pyramid rendering of current answers & current guess (Game loop state)
A specific user is selected by the admin to be the contestant
The admin opens up the contestant question dialog
Contestant submits their guess
Admin sees their submitted guess & decides whether to credit them one of the correct answers or reject.
- If rejected. Player loses a “life”
  - If no “lives” left, the admin will move to the next question
- If accepted- the answer is entered into CurrentAnswers for this question, reflected on the pyramid & in the score, and admin will again prompt the user for another guess.
Upon completion of X rounds (where X is the number of unique users), a final round is played where any user can enter an answer, and when they run out of answers- they lose their “life” (ability to submit answers). If 10/10 then they win the accumulated points.