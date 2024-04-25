# Rationale for using a Mesa Model

Mesa, an [Agent-Based Modeling Framework](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=25e969b8cf94d925afc38f6cc678cf22cc523f52) is a powerful tool used in various industries to create simulations of real-world scenarios to predict how agents respond when placed in a specific environment bounded by rules. An agent can be represented by an individual, specific groups of people, or even organizations, that all respond differently when placed in the same environment.

One example is the [boltzmann_wealth_model](https://github.com/projectmesa/mesa-examples/tree/main/examples/boltzmann_wealth_model) which illustrates using a simple example of agents exchanging wealth, how this framework functions. All agents start with the same amount of money. Every step, each agent with one unit of money or more gives one unit of wealth to another random agent. As the model runs, the distribution of wealth among agents goes from being perfectly uniform (all agents have the same starting wealth), to highly skewed -- a small number have high wealth, more have none at all.

# How we used Mesa

In our context of pricing optimization, we aim to find the optimal ticket price that maximizes revenue.
- Environment: Market for tourist attractions in Singapore
- Agents: Visitors to these attractions, further segmented into students, adults, and seniors

- Agents' attributes:
1. Accessibility: How convenient is it for the agent to visit the attraction, in terms of their mobility
2. Leisure Time: How much free time can the agent spare to visit the attraction
3. Max Price: What is the maximum price the agent is willing to pay for a ticket
4. Expected Satisfaction: What is the level of satisfaction an agent can expect to get if he visits the attraction
5. Price Sensitivity: How influential are price changes on the agent's decision to purchase the ticket (similar to [Price Elasticity of Demand](https://www.investopedia.com/terms/p/priceelasticity.asp))
6. Word-of-mouth: How influential is word-of-mouth on the agent's decision to purchase the ticket

For each agent, we simulated their preferences using the above attributes as well as some assumptions, including but not limited to:

- Students are generally more price sensitive
- Adults are assumed to have less leisure time
- Seniors typically have a higher chance of having mobility issues

## Steps to get optimized ticket price

- utility function:

We defined a function `calculate_utility` which uses the value of each agent's attributes to determine whether the agent will purchase the ticket. This function also took into account the competitor prices, when evaluating the impact of the agent's price sensitivity.

- optimize ticket price function:

Additionally, the `optimize_ticket_price` function ensures that ticket prices remain competitive in the market by considering competitor prices.


# Model Simulation

Our model simulation accepts two user-defined inputs:

1. Number of Visitors: This represents the anticipated total number of potential customers for the offered product/service.
2. Initial Ticket Price: This allows users to define a starting point for the pricing simulation.

Execute the model using a HTTP request to the API by clicking the "Run Simulation" button.

![Screenshot_6.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/01e4b904-e1a5-4edd-b48a-dee1528bdeda/cb202a38-c074-43e0-b2ca-71371efcc5a7/Screenshot_6.jpg)

The result is a dynamic grid model, showing the decision-making process of individual agents (representing potential customers) over several iterations (typically 10). Each iteration evaluates a different price point, with colors indicating whether agents purchase tickets at that price (green) or not (red). Hovering over grid points reveals details like the agent's purchase status. 

The grid starts all red in step 0, showing no purchases initially, and gradually shows the convergence of agents' decisions over iterations.

![Screenshot_8.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/01e4b904-e1a5-4edd-b48a-dee1528bdeda/67b2c4ea-d16f-48ef-8338-45c1e79850ad/Screenshot_8.jpg)

Following the grid display is a summary of the following

- Optimized Ticket Price
- Expected Passengers
- Expected Revenue
- Tickets Purchased Breakdown
- Tickets Not Purchased Breakdown

and a list of competitor pricing references.

# Testing and Evaluation
- Rubrics say we need: Comprehensive testing plan executed with thorough evaluation of results