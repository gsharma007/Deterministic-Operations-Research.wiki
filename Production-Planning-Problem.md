1. A manufacturing company needs to plan its production and inventory for the following T periods. The company manufactures n products and currently has Ii0 units of product i in inventory, for i = 1,...,n. The expected demand for the product i for periods t = 1,..., T is denoted by dit. Given the demand and production cost fluctuations, the company can produce more units of any product in any period and store them for future use. However, each unit of product i requires si units of storage space, and incurs in a storage cost of cit if stored in period t, for t = 1, . . . , T . The expected available storage space is ut for each period t = 1, . . . , T within the planning horizon. Furthermore, manufacturing a unit of product i requires hi hours of skilled labor, whose cost per hour fluctuates every period depending on the demand. This labor cost per hour is denoted by lit, for i = 1, . . . , n, and t = 1, . . . , T. Given the existing labor force, the company cannot allocate more than ki hours of labor in any period to manufacture product i. For this problem, suppose that units produced in period t can be used to satisfy the demand for the same period.

(a) (10 pts) Provide a compact linear formulation for this problem (i.e., using 􏰃 and ∀). Specify the decision variables, constraints, and objective function.
(b) (15 pts) Implement this formulation in AMPL using Gurobi. Use the following parameters. Report a detailed production and inventory plan for each product and each period.
* T: 6 
* n: 5

(c) Suppose that the demand forecast was inaccurate, and the demand forecast for each product in period 6 is now given by Table 4.
i. Can you satisfy the new demands with the existing resources? Explain.
ii. Suppose that you are allowed to hire additional skilled labor hours in any period
to work in any product at a cost of δit per hour, as specified in Table 5.