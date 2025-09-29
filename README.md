Exploration of an Agent Based Modeling approach to understanding collaboration patterns in companies

`collaboration.ipynb` builds a simple ABM for a collaborative environment in which people complete tasks. It randomly assigns some tasks the need to be delegated / completed by someone else. This adds these tasks to the others' backlog and the task can only be considered done when the delegate has completed it. 

# Key insights
- ABM is very helpful to test one's intuitions on "dynamic" systems. A bunch of the conclusions could also be reached by "Macro" analysis but being able to encode the micro rules increases trust. Furthermore, the graphs and data from simulation comes with an improved rigor which can be helpful in communication. 
- In collaboration, we explored how task dependencies on other people impact overall "economic" progress. Unsurprisingly, a high rate of tasks that require others' input increases the total amount of "tasks" to complete and due to the respective "waiting for others" the total time for completion is also increased. 
  - for fast progress, companies should therefore aim for a low rate of dependencies between tasks and try optimizing for this at the societal level too. 
