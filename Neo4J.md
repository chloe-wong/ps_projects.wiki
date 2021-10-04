# My Neo4J Project 

### Creating the Database

The following code loads data from CSVs into Neo4J, creating a segment of my database with 2 nodes and 20 homes:

**Load Foodbanks**<br>
`LOAD CSV WITH HEADERS FROM "file:///FBs.csv" AS line`<br>
`CREATE(:FB{FBID:toInteger(line.FBID), name:line.Name, location:line.Location, carriers:toInteger(line.Carriers),carriercapacity:toInteger(line.CarrierMax), foodunits:toInteger(line.Units)})`

**Load SOS**<br>
`LOAD CSV WITH HEADERS FROM "file:///sos.csv" AS line`<br>
`CREATE(:SOS{SOSID:toInteger(line.ID),  location:line.Location,size:toInteger(line.People),status:line.Status})`

**Load roads connecting FBs**<br>
`LOAD CSV WITH HEADERS FROM "file:///roads.csv" AS line`<br>
`MATCH(n1:FB{FBID:toInteger(line.FromFB)}),(n2:FB{FBID:toInteger(line.ToFB)})`<br>
`CREATE path = (n1)-[:PATH {name:'FBOnlyRoad-' + line.ID, weightedDistance:toInteger(line.DistanceKM)}]->(n2)`
 
**Load roads connecting SOS**<br>
`LOAD CSV WITH HEADERS FROM "file:///SOSroads.csv" AS line`<br>
`MATCH(n1:SOS{SOSID:toInteger(line.FromSOS)}),(n2:SOS{SOSID:toInteger(line.ToSOS)})`<br>
`CREATE path = (n1)-[:PATH {name:'SOSOnlyRoad-' + line.ID, weightedDistance:toInteger(line.DistanceKM)}]->(n2)`
 
**Load roads connecting FB->SOS**<br>
`LOAD CSV WITH HEADERS FROM "file:///FBSOSroads.csv" AS line`<br>
`MATCH(n1:FB{FBID:toInteger(line.FB)}),(n2:SOS{SOSID:toInteger(line.SOS)})`<br>
`CREATE path = (n1)-[:PATH {name:'FBSOSRoad-' + line.ID, weightedDistance:toInteger(line.DistanceKM)}]->(n2)`
 
![Full Graph](https://user-images.githubusercontent.com/66992547/135901852-95d996c7-7362-46b0-81bf-37ee46d673d2.png)


***

### Parameters 

The two classes of nodes used these parameters to model real-world factors: 

![Parameters](https://user-images.githubusercontent.com/66992547/135901992-4ced0777-0c44-42c1-abe0-0d4279594e67.PNG)


***

### Finding an Efficient Path 

The algorithm goes through these stages:
1. Creating a graph data science demo graph (excluding any homes that were previously serviced)
2. Finding all paths traversing a given number of nodes 
3. Ordering the paths by total weight (modelling traffic)
4. Displaying only the shortest path to the user

**(1) Creating a GDS Demo Graph Excluding "TRUE" nodes**

`CALL gds.graph.create.cypher(`<br>
` 'demoGraph',`<br>
` 'MATCH (n:FB) RETURN id(n) AS id, labels(n) AS labels UNION MATCH (n:SOS {status:"FALSE"}) RETURN id(n) AS id, labels(n) AS labels',`<br>
` 'MATCH (n)-[r:PATH]->(m:SOS) WHERE n:FB or n:SOS RETURN id(n) AS source, id(m) AS target, r.weightedDistance AS Distance',`<br>
` {validateRelationships: False}`<br>
)
`

**(2, 3, 4) Find Shortest Path With Specified Number of Nodes**

`MATCH (fb:FB {name: 'kEATchen'})`<br>
`CALL gds.allShortestPaths.dijkstra.stream('demoGraph', {`<br>
` sourceNode: fb,`<br>
` relationshipWeightProperty: 'weightedDistance'`<br>
`})`<br>
 
`YIELD index, sourceNode, targetNode, totalCost, nodeIds, costs, path`<br>
`WITH`<br>
` index,`<br>
` gds.util.asNode(sourceNode).name AS sourceFBName,`<br>
` gds.util.asNode(targetNode).SOSID AS targetSOSID,`<br>
` totalCost AS totalWD,`<br>
` [nodeId IN nodeIds | gds.util.asNode(nodeId).SOSID] AS SOSIDs,`<br>
` costs AS weightedDistances,`<br>
` size([nodeId IN nodeIds | gds.util.asNode(nodeId).SOSID]) as counts,`<br>
` nodes(path) as path`<br>
 
`WHERE counts = 5`<br>
`RETURN index, sourceFBName, targetSOSID, totalWD, SOSIDs, weightedDistances, path`<br>
`ORDER BY index`<br>
`LIMIT 1`

The effects are visualised in the images below: 

![Cutting_down_paths](https://user-images.githubusercontent.com/66992547/135902034-22199262-200b-4a46-98f5-b503dc44d8dd.PNG)

***

### Removing Serviced Nodes 

To ensure the most urgent homes receive aid and also preserve serviced nodes, the algorithm ignores (but does not remove) nodes that are set to TRUE indicating "serviced". This allows the node's status to be changed later and re-enter pathfinding. 

**Update Status of SOS Nodes (False --> True)**

`WITH [2,10,20,15] as IDs`<br>
`MATCH(n:SOS) WHERE n.SOSID in IDs`<br>
`SET n.status = TRUE`<br>
`RETURN n`

A new path will be returned when the pathfinding algorithm is run again: 

![last](https://user-images.githubusercontent.com/66992547/135902096-b71baa98-8592-4d32-835b-00f4b75a7f0b.PNG)



