# CS 370 Project Two: Pirate Intelligent Agent

## What code was I given? What code did I create myself?

I was given the TreasureMaze.py and GameExperience.py files, which handle the maze environment and the replay memory, and most of the notebook, including the neural network itself.

The part I wrote myself is the qtrain() function, which is the deep Q-learning loop that trains the pirate. Each training game starts on a random free cell and at every step the model either picks a random valid move (exploring) or the move that its neural network gives the highest Q value (exploiting). The model then trains on a random batch of 32 moves from the memory, mixing moves from different games and different parts of the maze. I also used a target network, which is a copy of the model that only gets updated every 50 games, so that the target the model is learning towards will stay stable in between moves. Training stopped at game 257 after about 6 minutes, once the pirate was able to win from every free cell.

## What do computer scientists do and why does it matter?

At the core, computer scientists take messy, real-world problems and turn them into structured, working solutions that people can actually rely on. More and more often nowadays that means building intelligent systems, which gather data, analyze it, and make autonomous decisions.

It matters because these systems affect what millions of people see, what they buy, and sometimes even whether they get a job. AI is becoming a bigger and bigger part of our lives, and especially in software development, which is why I think that CS 370 was a perfect course to finish my degree with.

## How do I approach a problem as a computer scientist?

First I make sure I understand the problem well, so I'm not working on the wrong thing. Then I believe a great approach is to break big and complicated problems into smaller and more manageable ones. This makes the path forward crystal clear, and it changes the focus from building the entire project into just finishing the next little piece and the next one and so on.

I also try to think about the simplest way (that scales) to solve a problem and build on that, and when something doesn't work as expected, I experiment by changing one setting at a time and keeping the rest exactly the same.

## What are my ethical responsibilities to the end user and the organization?

To the end user, my biggest responsibility is fairness and privacy. These models are essentially a "black box", so biases can get unintentionally introduced during training and they are really hard to catch. I think including "direct impact" users or discrimination experts in the process would help the team catch issues that engineers wouldn't even think of. I also believe we shouldn't train AI on people's data by default without explicit consent, or punish those who opt out.

To the organization, I think ethics by design is the right approach, which means keeping in mind the consequences on fairness and privacy from the very first design meeting instead of later trying to patch things after launch. Personally I think that losing a tiny bit of performance is a fair price to pay for being compliant and creating more trust with users.