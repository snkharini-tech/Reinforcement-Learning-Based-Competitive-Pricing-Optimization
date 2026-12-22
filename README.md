
# Reinforcement Learning-Based Competitive Pricing Optimization

## About the Project

This project focuses on optimizing delivery fee strategies for two competing food delivery platforms, FoodFast and QuickBite, using Reinforcement Learning.

The project uses the Q-Learning algorithm to help both platforms learn suitable delivery fees based on customer demand and profit. It simulates a competitive market where both platforms interact and improve their pricing strategies through repeated learning.

## Objectives

- To define two competing food delivery platforms.
- To identify possible delivery fee actions for both platforms.
- To formulate a customer demand model based on delivery fees.
- To calculate revenue and profit for both platforms.
- To implement Q-Learning for pricing optimization.
- To evaluate rewards and profits of both platforms.
- To identify the optimal pricing strategy.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Random Module
- Reinforcement Learning
- Q-Learning Algorithm
- Visual Studio Code (VS Code)
- Jupyter Notebook

## Algorithm Used

### Q-Learning

Q-Learning is a Reinforcement Learning algorithm that helps an agent learn the best action through rewards and repeated interactions.

In this project, FoodFast and QuickBite act as two learning agents. They select delivery fees and update their Q-Tables based on the profits received during training.

## Project Workflow

1. Define two competing food delivery platforms.
2. Set available delivery fee actions.
3. Create a customer demand model.
4. Calculate revenue and profit.
5. Initialize Q-Tables for both platforms.
6. Train both agents using Q-Learning.
7. Calculate average profit and customer demand.
8. Identify the recommended delivery fee strategy.
9. Compare platform performance using charts.

## Visualizations

### 1. Average Profit Comparison

A bar chart compares the average profit of FoodFast and QuickBite.

### 2. Customer Demand Share

A pie chart displays the average customer demand percentage of both platforms.

## Expected Output

- Updated Q-Tables for both platforms.
- Average profit of FoodFast and QuickBite.
- Average customer demand.
- Recommended delivery fee for both platforms.
- Identification of the more profitable platform.
- Average profit comparison bar chart.
- Customer demand share pie chart.

## How to Run the Project

1. Install Python in your system.
2. Open Visual Studio Code.
3. Install the Python and Jupyter extensions.
4. Open the `RL.ipynb` file in VS Code.
5. Install the required libraries in the VS Code terminal:

```bash
pip install numpy matplotlib ipykernel
```

6. Select the Python kernel in the notebook.
7. Click **Run All** to execute all the cells.
8. View the output and generated charts.

## Conclusion

This project demonstrates the application of Reinforcement Learning in competitive pricing optimization. Using the Q-Learning algorithm, both food delivery platforms learn delivery fee strategies based on customer demand and profit. The project compares their performance through rewards, average profits, and customer demand to identify suitable pricing strategies.
