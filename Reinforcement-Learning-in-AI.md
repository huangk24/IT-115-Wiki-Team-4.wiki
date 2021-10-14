# Introduction
Reinforcement learning is a new approach in machine learning that is helping shape the next generation of artificial intelligence(AI). These techniques have been inspired by how humans shape their own decision-making models, through positive and negative experiences.

Before understanding the techniques used in reinforcement learning, we must understand machine learning and AI.

## What is AI or Machine Learning?

Alan Turing, pioneer in artificial intelegence, gave early concepts of AI by imagining of “...a machine that can learn through experience”. With this idea in mind, he concluded “possibility of letting the machine alter its own instructions provides the mechanism for this”. His early concepts on machine learning helped create the foundation of AI in computer science. 

Machine learning, a form of AI, is a machine (or software) that can manipulate its own programing to improve its performance on a task based on input data provided.

## Types of Machine Learning
There are two types of machine learning :

1. **Supervised** - When the input data is labeled by humans. Ex) a human labels certain data into groups.

2. **Unsupervised** - Input data with no labels. Ex) The machine groups data itself, finding patterns and relationships with the data provided. ([Deepsense.AI](https://deepsense.ai/what-is-reinforcement-learning-the-complete-guide/))

Deepsence, an analytics company focusing on solutions using AI, used an AI to help identify which customers were about to cancel their subscription service (known as churn). They created an algorithm that could group similar people based on customer data. An unsupervised AI grouped the data that helped the company identify customers with a high churn rate.

## What is Reinforcement Learning in AI? 
Reinforcement learning uses a gamified system to help reinforce the **agent** (AI) to perform a desired task (like walking or winning a game of pong). Point values (positive or negative) are assigned to reward certain behaviors and actions in the environment.

Within each simulation, the agent will explore the environment with through action (or current inputs known as state). In supervised learning, labels will explicitly tell the AI weather each current action (**state**) is correct, but with unsupervised learning there is no explicit ‘correct way’ in accomplishing the task. Once the AI has completed the task, a human reflects and assigns point values (**credit assignment**) based on certain game states that contributed towards completing the task.

Credit assignment helps the AI develop a policy network. Policy network is where the AI uses probability to help determine what actions will help it acquire the greatest number of points. The more experience the AI has exploring the environment, the more sophisticated and complex the policy network becomes.

![AI learning advanced techniques with Reinforcement Learning](https://thumbs.gfycat.com/TiredScratchyBat.webp)

## Problems

Rising issues using this method of learning:

- **Credit Assignment Problem**: Since point value help the AI figure out its policy network for the environment, negative points can cause the AI to reduce the probability of performing certain game states, even though they helped towards achieving desired goal. ([Insights](https://youtu.be/JgvyzIkgxF0))

- **Exploration vs Exploitation**: The AI could use its knowledge to set a policy to maximize rewards, but the method may not be the optimal solution. Exploration can, eventually provide the most efficient policy in accomplishing the task but will require a ton of data sets to acquire the experience. ([PBS](https://youtu.be/nIgIv4IfJ6s))

- **Scalability**: With new environments means new credit assignments and possibility of exploitation problems. Increase in variables in the environment the agent must keep track of, the more data the AI will need to create its complex policy network. ([Insights](https://youtu.be/JgvyzIkgxF0))

![AI Exploits environment and never finishes the game but has high scores!](https://thumbs.gfycat.com/InfatuatedSinfulChinchilla.webp)

# Conclusion

Reinforcement learning mimics human learning mechanisms that help shape our current actions (state) and decision-making (policy) as humans. We gain feedback through experiencing the world through an array of positive and negative experiences (credit assignment). Like Ai’s in reinforcement learning, we could exploit our current situation for our benefit or explore the environment for a better policy at the cost of time. We are getting one step closer to developing an AI that can finally beat Alan Turing’s [imitation game](https://en.wikipedia.org/wiki/Turing_test).

## Sources

What is reinforcement learning? The complete guide, Accessed 10/07/2021
[https://deepsense.ai/what-is-reinforcement-learning-the-complete-guide/](https://deepsense.ai/what-is-reinforcement-learning-the-complete-guide/)

Crash Course on Reinforcement learning by PBS Digital Studios, Accessed 10/08/2021
[https://youtu.be/nIgIv4IfJ6s](https://youtu.be/nIgIv4IfJ6s)

An introduction to Reinforcement Learning by   
Arxiv Insights, Accessed 10/08/21
[https://youtu.be/JgvyzIkgxF0](https://youtu.be/JgvyzIkgxF0)

Alan Turing and the beginning of AI, Accessed 10/10/21
[https://www.britannica.com/technology/artificial-intelligence/Alan-Turing-and-the-beginning-of-AI](https://www.britannica.com/technology/artificial-intelligence/Alan-Turing-and-the-beginning-of-AI)

Isaac's page