# Redesign a Lab
**Cashier Lab**

I won't say this was my least favorite lab, it was simply one that I could come up with a revision for. I, personally at least, don't think problems in the example are the way to go. Instead, I would keep the example as something to look back at while solving the problem. Another thing was the possibility to go a little more in depth with human interaction in the program.

I would redisign this lab to something closer to the library program. For example, I would consider making a vending machine where you put in the soda you want and it asks you conformation, then it 'dispenses,' so to speak, the soda you ordered. 

**The Lab Problem**

I'm reading that you wanted a debugging problem, so I will include one, but again, I don't think they are that beneficial. I think being able to look at a finished example is much more beneficial.

int averageScore = 5;

System.out.printf("The average score for the blue team was %f", averageScore);

This code expects a float or a double for the average score but instead recieves and int, so it will error. This is precisely what we want, as the fix is to replace the f with a d, so that it will take an int instead. The actual problem could be more complicated, as to provide red herrings, but this should be sufficient enough.

"In what scenarios would we need to ask the user for input?"

"How do we deal with case sensitivity? What happens when they input yes instead of Yes?"

"Are there any answers they can put that will cause the program to behave unpredictably? If so, how could we fix them?"

A check in here, for the TAs to ask those questions, so the students know the answers before trying to start coding.

Create a program that will ask what soda you want. After that it should say if it has that soda, if it doesn't, if it didn't recognize what you typed, or stop if you decided you didn't want one. Then if it has that soda it should ask for confirmation, and respond accordingly.
