Welcome to the Daan_Knowledge_Graph wiki. As of now we are using this to store the knowledge graph repositories. Each repository will have its own page. That page will have a link to the repository in Google drive and a history of where the data was loaded from and what changes were made. Also, I'm adding pages with pointers to the CSV files. This way we have a record for each ontology as to where the raw data came from. Any Wiki page that has a title like "Repository..." is a (link to) a knowledge graph. Any file that starts with "CSV..." contains links to the Google drive directory or specific CSV files that were used for a repository. 

Going to post the Wiki page for the latest graph on this page so people don't have to compare dates: 

Now that I've loaded all the available data, I've created two versions. This version has all the data. I also made a new change where I added data from the Global Givings CSV fille to both graphs. There wasn't much data so adding it to the pruned graph still kept it under 5M: 

[Latest Graph With hasLocation Links 12-15-23](https://github.com/mdebellis/Daan_Knowledge_Graph/wiki/KG-12%E2%80%9015%E2%80%9023)

That version is a bit over the 5M triple limit for the free version of AG. I can use it but people without a license won't be able to. So, I did a SPARQL query to find sparse NGOs: ones that didn't have data like links to any SDGs, no location, no website. I found a query that got it under 5M triples and deleted the NGOs that had the sparcest data so anyone can use this. I'll set this up on the hosted version of Alleg4oGraph as well: 

[NGO Pruned to Stay Under 5M Limit 12-15-23](https://github.com/mdebellis/Daan_Knowledge_Graph/wiki/KG-12%E2%80%9015%E2%80%9023)

