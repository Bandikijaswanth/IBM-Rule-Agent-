# IBM-Rule-Agent-
AIM

To implement a rule-based agent that performs an action based on logical conditions.

PROCEDURE
Initialize the input conditions: obstacle and speed
Check if an obstacle is present
Check if speed is greater than zero
Apply the logical AND condition
If both conditions are true, execute Stop action
Display the result
CODE
# Input conditions
obstacle = True
speed = 5   # non-zero speed

# Rule-based decision
if obstacle and speed > 0:
    action = "Stop"
else:
    action = "Move"

# Output
print("Action:", action)
OUTPUT

Action: Stop

RESULT

The rule-based agent successfully executes the Stop action when both conditions are satisfied.
