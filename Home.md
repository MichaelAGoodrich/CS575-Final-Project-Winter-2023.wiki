Welcome to the CS575-Final-Project-Winter-2023 wiki!

## Graph Data Science Process
* Gather data
* Clean data
* Create graph schema
* Form knowledge graph
* Use graph projections and graph merge operations
* Analyze network properties

## Evaluate Complex Contagion Process
* Use network properties to design a contagion strategy
* Add structural elements to the network to enable an agent-based evaluation of the strategy.
* Measuring the effectiveness of the strategy.

## Discussion of Unfamiliar Process Steps
There are two items in the lists above that we haven't talked about in class, but they seem like they will be necessary. The first is _graph merge operations_ from the graph data science process. The most simple graph schema treats gender and age range as separate vertices in the graph. It seems likely that we'll be interested in a graph where gender and age need to be labels on the same graph. We need to figure out how to create a new graph that merges age and gender. It also seems likely that we'll be interested in a graph where we target groups within specific countries, so we might need to be able to merge country and age attributes.

The second is _add structural elements_. This step is based on something that Jonathan said in class. Our goal is to design a complex contagion that promotes a mental health intervention to benefit as many people as possible. If we simply treat our group categories as the nodes in the network then we end up with ten nodes: two genders X five age groups. We'll likely want to synthesize a graph that creates nodes that represent individuals sampled from those subgroup categories, joined by assortative mixing within and across the age groups. That will allow us to simulate the contagion on a graph that allows us to evaluate how many specific at-risk individuals are reached.

