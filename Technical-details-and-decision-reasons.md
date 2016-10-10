## Data representation  
Big part of this project was to figure out, which data and which relationships are important and how to manage them. All events related to lateral movement have a source and a target and provides us with some information about them. For example we know that the source had ip 123.45.67.89, user name Dean and machine name Registrar and target was a machine named Studen-pc. This can be represented thanks to EventData and EventDatum class. 
Each datum (ip 123.45.67.89) is represented as a EventDatum instance and collection of those instances is instance of EventData.

Than we can transform EventData into nodes and edges in graph. Each datum is a node.
Than we can look for a specific datum pairs that can be easily interpreted. For example if EventData contains datum about source ip and datum about target ip, we can make a link between corresponding nodes in our graph. 
Resulting graph contains clusters, that correspond to given machines and their users.

## Graph serialization/representation

Having a JSON as a main form of serialization does not sound very cool, awesome or sane. However this format has a few very important advantages. It is parseable by javascript as well as python and it is human readable. That means no dependencies and easy data transport to javascript visualization. Moreover it allows to store graphs very easily in text files or in text columns of any database.  

Another option would be to use graph databases. We would gain an level of abstraction, query language, better storage and fast traversing. Graph database engines work fine, problem is in graph storage backends. We would need a graph database and storage backend that support attribute graphs. Moreover we would need a storage backend that is not in memory. Setting up those things is not an easy task to do compared to setting up an postgres database and I think no security analyst would be willing to do so.
