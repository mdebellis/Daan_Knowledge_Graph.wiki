[NGO CBFRT2PS 7-4-23](https://drive.google.com/file/d/1BL0FY8mbWnTWzsBIxtUzZurxXMCpgY59/view?usp=sharing)

Started with repository [Knowledge Graph 6-14-23](https://github.com/mdebellis/Daan_Knowledge_Graph/wiki/Knowledge-Graph-6-14-23)
Changes on that were CBFRT2 (see that page for details) Then made following changes:
1) Found sparse NGOs defined as NGOs with no values for any of the following properties: 
ngo:avgMonthlyExpenditure, ngo:fulltimeEmployees, ngo:objectives, ngo:orgType 
Deleted those NGOs to give more space so that graph will still remain under AllegroGraph community limit of 5M triples. 

2) Added links to SDG goals by keyword matching on SDGGoals and ngo:missionStatement. This is only to test the GUI (and also to remain under triple limit). 