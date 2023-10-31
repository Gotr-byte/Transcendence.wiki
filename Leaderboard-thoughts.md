Id like to propose some thoughts to the leaderboard. The easiest way is to calculate the leaderboard based on the match history in the database. Which could look like following:

Win - 100 Points

Loose - 0 Points

Goal - 5 Points

We should then just figure out how we handle a disconnect from one user, one idea would be to count the match as a 1-0 win for the player who was left. That way he still gets 105 points, the leaving player gets 0 points.

Ill go and implement that logic for now, we can change it later its just changing numbers in the end