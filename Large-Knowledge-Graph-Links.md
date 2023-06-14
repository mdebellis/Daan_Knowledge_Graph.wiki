I've removed earlier versions. This is the latest version with no duplicate triples and all the data from the current database loaded: [Daan Knowledge Graph Complete 6-13-23](https://drive.google.com/file/d/1s6-pZriJ8EeTWkc1g48Hj8QHkKdzJt-K/view?usp=sharing)

The latest version is the link below. I'm using the following naming scheme for the files:

c: The contacts table is loaded

b: The background table is loaded

f: The finance table is loaded

r: The registration table is loaded

tn: Transformations 1-n have been performed. The current transformation number is 2. The transformations are:

t1: Created labels for all the NGOs based on the value of their ngoName property. For names that have "Best" in them I truncated the name and removed all the text starting with "Best" and after. I transformed the literals in the avgMonthlyExpenditure to xsd:decimals. Note: From what I've seen so far, there seems to be numeric data for that property and the totalExpense property. The totalExpense property already has a datatype of xsd:decimal so I think (but not sure) those values may be xsd:decimals already. Need to check this.

t2: Added FTIs for SDGs and NGOs.
 
SDG-FTI indexes two properties: goalDescription and indicatorDescription (remember that the SDG graph is in the sdg namespace, not the ngo namespace). 

NGO-FTI indexes the description, ngoName, missionStatement, and vision.  Note: I just realized there is a Dublin Core annotation property also called description. That shouldn't be a problem since it is in a different namespace but I think I'll delete it because it's hardly used and could lead to confusion. In AllegroGraph the dublin core property has a capital D. 

[NGO CBFRT2 6-14-23](https://drive.google.com/file/d/1McocETQG7XJQBB5ccL4LJ7b7hhTOywhA/view?usp=sharing)
