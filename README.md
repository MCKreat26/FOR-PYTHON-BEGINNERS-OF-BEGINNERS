WELCOME TO BEGINNER COURSE Nº1
For this you must know how to use if, elif, else
Some methods such as .append() and .remove()
Dictionaries
'while' and 'for' loops
functions and manipulating str and int
COPY ALL OF THIS INTO A PYTHON IDE

#EX. OF: 'if elif else'
name = input("what is ur name? ").title().strip() 

#variable that asks users what their name is. .title() makes the first letter automatically upper case and the .strip() takes off extra spaces etc.

if name == "Bob":
  print("Hi Bob.")
elif name == "John":
  print("Hi John.")
else:
  print("Don't know u.")



#EX. OF: 'while' loops

while True: #true is just what u put for a running while loop
  name = input("What is your name? ").title().strip()
  if name == "Bob":
    print("Hi Bob")
    break #breaks out of line of code
  else:
    print("idk u, put ur name again") 
    #No break so it goes through code again

#EX. OF: 'for' loops

numbers = [1, 2, 3, 4, 5]
user_num = int(input("what number?"))
if user_num >= 1:
    for x in range(1, user_num+1):
        print(f"{x}")
#x is just a temporary variable, u can literally put anything for it. This loop translates to: for x being in between 1 and the user's input plus one, => outputs x
        
numbers.append(user_num)
print(numbers) #adds the number the user typed into the list of numbers


#EX. OF: A FUNCTION

def receipt(name, number_of_items, total_price)
print(f"HELLO {name}")
print(f"total of: {number_of_items} items")
print(f"cost: ${total_price})




