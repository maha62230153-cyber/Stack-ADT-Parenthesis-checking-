
# Parenthesis Checking using Stack

stack = []

expr = raw_input("Enter expression: ")

balanced = True

for ch in expr:
    if ch == '(':
        stack.append(ch)
    elif ch == ')':
        if len(stack) == 0:
            balanced = False
            break
        else:
            stack.pop()

if len(stack) != 0:
    balanced = False

if balanced:
    print "Parenthesis are balanced"
else:
    print "Parenthesis are not balanced"


OUTPUT 


Enter expression: (a+b)*(c+d)
Parenthesis are balanced
