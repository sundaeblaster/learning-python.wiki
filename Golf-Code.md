# Golf Code

This code is set on the basis of **18 holes** and **10 golfers**. The code will generate a random par and score for each hole and golfer. Then, will take the scores and list the stats like average, hardest hole, etc.

### Requirements
* Random par scores
* Random golfer scores
* Sum of golfer score
* Average golfer score
* Types of scores by golfers (par, birdie, eagle, etc.)
* Hardest and easiest score
* Winner of 18 holes

### Random par scores
```python
parScores = []
def getParScores():
   for i in range(1, 19):
       score = random.randint(3, 5)
       parScores.append(score)
       total_par = sum(parScores)
```

This code gives each hole a random par from 3 - 5 and gives it a variable. This helps lay the way for the golfer scores to be randomized with the par of the hole.

###

