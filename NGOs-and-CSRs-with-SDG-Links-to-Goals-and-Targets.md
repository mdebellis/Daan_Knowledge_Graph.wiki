Previous Version: [NGOs w SDG Links](https://github.com/mdebellis/Daan_Knowledge_Graph/wiki/Knowledge-Graph-w-NGOs-and-SDGs-Links)  
This version has NGOs and CSRs. It has links for the NGOs and the SDGs but this version has links to Targets as well as Goals. 

Note from 8-18-23: Updates this to new version. There was an issue with the links from Goal 5 to its Targets. It has been fixed. 

This takes the last graph and adds the following:

1) keyword values for all the Targets

2) hasSDGGoal and isSDGGoalFor values linking NGOs to SDGs and vice versa using the keywords. For both the Goals and Targets. I think 90%+ of the Indicators have descriptions that are virtually identical to a Target so there isn't much point in matching them right now. It will take a lot of work (to manually add the keywords) for little value (since the keywords for the Indicator will end up being identical to the Targets most of the time. 

3) I made all the instances of FundingOrganization instances of prov:Organization and CSRProgram. 

4) I made all instances of NGORecipient instances of prov:Organization. 

5) I deleted any duplicate triples, I think I added some redundant triples but I wanted to make sure all the needed links were there so we didn't need to run the reasoner. 

6) Additional Edit: I replaced the previous file with a newer version. The previous version didn't have rdfs:label values for the CSR objects, this one does. 

[NGO SDG Target Keywords 8-18-23](https://drive.google.com/file/d/10SUKonPUmDXS1bdwheNTDnnAcvHTNdKk/view?usp=sharing)