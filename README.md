# What Should a Retailer Keep in Stock?
ECON 3015A | Programming for Economics and Analytics
Cal Poly | Fall 2026

## Project Overview
Every retailer has to decide how much of each product to stock before knowing how much customers will actually buy. If a store stocks too little, it loses sales and disappoints customers. If it stocks too much, it ties up money in products that go unsold and pays to store them. Shelf space makes the problem harder, because stocking more of one product means stocking less of another.

In this project I investigated how a retailer should allocate limited shelf space among products when demand is uncertain, and how the answer changes when space is scarcer or when products take up different amounts of room. This matters because a good stocking rule can help a business use its money and space more profitably, and a bad one can be less profitable even when the shelves are full.

## Data and Methodology
The data is hypothetical and comes from the starter code for my class, which simplifies the model in an original research project. There are three products, A, B, and C. For each product, the data gives its average demand, selling price, cost to the retailer, cost of storing each unsold unit, and penalty for each unit of customer demand it cannot meet. Product C is the most expensive and has the lowest demand, while product A is the cheapest and has the highest demand.

Because the retailer does not know demand in advance, my program simulates 500 possible demand scenarios, drawing random demand for each product from a Poisson distribution centered on its average demand. For any stocking plan, the program calculates the profit in each scenario, which is calculated as: revenue from the units sold, minus what the retailer paid for the units it stocked, minus the cost of storing leftover units, minus the penalty for unmet demand. It then averages the profit across all 500 scenarios. A grid search checks every stocking plan that fits on the shelf and picks the one with the highest average profit. I compare that plan with a simple alternative that stocks the same number of units of every product.

The model assumes that demand for each product is independent of the others, that the retailer makes one stocking decision for one period, and that unsold units have no resale value. The random seed is fixed, so the results are the same every time the code is run.

## My Contribution
The starter code provides the demand simulation, the profit function, and the grid search. I added two changes to see how sensitive the answer is to the shelf space available.

First, I reduced the shelf capacity from 12 units to 6. I had tried increasing it, but the best plan did not change, since the best plan already left space unused. Cutting the capacity makes the space constraint matter, so I could see how the stocking decision responds when space is scarce.

Second, I added product size. The original model assumed every unit of every product takes up the same amount of shelf space, which is rarely true in real retail stores. I gave product A a size of 1, product B a size of 2, and product C a size of 3, so that the most expensive product also takes the most room. This was my own assumption, not data. I rewrote the grid search so that a plan fits on the shelf only if the total space it uses is within the capacity of 12.

## Results
The table and chart below compare the best stocking plan under the three sets of assumptions. In every case, the plan found by the grid search earns more than the plan that stocks equal amounts of each product.

| Scenario | Best plan (A, B, C) | Shelf space used | Best average profit | Equal-stock profit |
|---|---|---|---:|---:|
| Baseline (capacity 12) | (4, 3, 2) | 9 | \$35.55 | \$21.49 |
| Capacity 6 | (3, 2, 1) | 6 | \$26.62 | \$23.99 |
| Extension (product sizes, capacity 12) | (3, 3, 1) | 12 | \$30.14 | \$23.99 |

![Best achievable profit under each set of assumptions](results.png)

In the baseline, the best plan stocks 4, 3, and 2 units, which matches the average demand for each product and uses only 9 of the 12 available spaces. The equal-stock plan earns much less because it overstocks product C, the product that is most expensive to store and unlikely to sell.

When I cut the capacity to 6, the best achievable profit fell by \$8.93, and the best plan shifted to (3, 2, 1). The gap between the best and second-best plan also grew, from \$0.39 to \$2.03, which means a poor allocation costs more when space is scarce.

When I added product sizes, the baseline's best plan no longer fit, because it would need 16 units of shelf space. The best plan that fits is (3, 3, 1), which earns \$5.41 less than the baseline. The shelf now fills completely, and the largest product, C, drops from 2 units to 1.

## Conclusions and Limitations
The main lesson is that a retailer should not fill the shelf or split it evenly. It should stock each product according to how much of it customers will probably want and how costly it is to guess wrong in either direction. When space is plentiful, those demand and cost considerations drive the decision. When space is scarce or products differ in size, space itself has a cost, and it makes sense to think about the profit a product earns per unit of shelf space, not only per unit sold. The product-size results are consistent with this, since the large, expensive product C is cut back. I did not directly test a profit-per-space ranking, so I treat that as an interpretation rather than a finding.

There are important limitations. The data are hypothetical, and the product sizes are my own assumption, so the results describe this model and not a real retailer. Demand is assumed to be Poisson and independent across products, but real demand can be correlated (for example, products that substitute for each other) and can change over time. The model covers a single period and gives leftover units no resale value, whereas the original research uses dynamic programming for multi-period decisions. The plans are also scored on the same 500 simulated scenarios used to choose the best one, and the top plans are close. For example, (3, 3, 1) beats (4, 2, 1) by only about \$1, so I would not claim it is definitively better. Finally, checking every plan works for three products but would not be practical for a large number of products.

With more time, I would test how sensitive the results are to my choice of product sizes, give leftover units a resale value, check the best plans on a fresh set of simulated demand, and use real sales data to see whether the model's assumptions hold.

## Project Resources
- [Jupyter Notebook](https://github.com/hazenmontgomery/Retailer-Inventory/blob/main/Final_Program.ipynb)
- [Original Project](https://github.com/INFORMSJoC/2024.0710)
- [Data Source](https://github.com/hazenmontgomery/Retailer-Inventory/blob/main/E3015_Retail_Starter-2.ipynb)

This project was completed as part of ECON 3015A
at California Polytechnic State University.
