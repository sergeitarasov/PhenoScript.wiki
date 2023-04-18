(UNDER DEVELOPMENT)

It may be helpful to view the semantic description of species as a graph where nodes represent phenotypic features and edges represent relationships among the nodes. Phenoscritpt aims at providing the simplest and  user-friendly approach to constructing such graphs. 

Specifically, nodes represent a particular instance or entity that belongs to a certain ontology class. A morphologist would define a node as a particular anatomical observation about a particular organism or group of organisms. The observation that your cat has claws, for example, corresponds to creating a node in Phenoscritpt. Additionally, nodes can represent (meta)data about morphological (or other) observations, such as length of morphological structure, voucher id, or any other kind of information. 

Edges are used to express how nodes are related to each other. In cats, the claws are located on the toes and have the characteristic of being sharp. In this case, 'located on' and 'have characteristic' are the edges. The terms for nodes and edges are taken from ontologies that users must define prior to using Phenoscipt. The description of phenotypes typically requires the use of a dozen ontologies.

To gain a deeper understanding of semantic descriptions, let's examine them from a technical standpoint. 

What is ontology and how it helps analyzing phenotypic data?

Ontologies are computer technologies, such as databases or computer programs, that are used to represent and reason about knowledge in a particular domain; computers can interpret and understand the knowledge represented in the ontology. 

Also, the term ontology refers to a branch of philosophy that deals with the study of existence, reality, and the relationships between entities. Since both of them are conceptually similar, computer scince borrowed the 'ontology' from philosophy. 

Phenoscript language aids coding phenotypes and traits into standard ontology format (OWL). Next, OWL can be pprocessed for automatic comparion of phenotypes and other queries.