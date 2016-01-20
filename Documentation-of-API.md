Process Centric Service
* getUserGoals() - method returns the goals which were defined by user.
* getUserInfo() - returns personal user data, such as firstname, lastname, birthdate and measures.

Business Logic Service (SOAP)
* deleteUserGoal() - method, which deletes the goal, which was defined by user.
* getUserNotifications() - if the goal was defined by user this method shows the current state of the goal. If the goal is not achieved yet it will be shown how much left to acieve the goal. If the goal was achieved the current progress will be shown.
* updateGoalProgress() - allows to user to insert his current progress. After the goal was udated the progress for the day is counted and compared with the goal value which was defined by user. Depinding on that whether the goal was achieved or not achieved user will get different notifications. In case if goal was achieved or overachieved the congrats picture will be shown.

Storage Service
* updateUserInfo() - allows to update user info such as firstname, lastname, birthdate and measures.
* updateUserGoal() - method, which allows to put the new value to the goal that was defined by user.
* getUserMeasureHistory() - return the history of the user measures.
* getRandomQuote() - method that returns random quote
* getCongratsPicture() - method that returns picture in which pixels where replaced by ASCII signs.

Local Database Service
* getUser() - method that returns user from database
* saveUser() - method that saves user to database   