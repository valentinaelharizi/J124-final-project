# Beyond Championships: Which Countries Consistently Reach the World Cup Semifinals?


The FIFA World Cup is usually remembered through its champions: Brazil’s five titles, Argentina’s recent victory in Qatar, or France’s modern success. But focusing only on champions can hide which countries consistently perform at the highest level over time. Repeated semifinal appearances, then, may better reflect long-term soccer strength. 

For this project, I analyzed which countries most frequently reached the World Cup semifinals. I also examined how semifinal appearances have distributed geographically over time. 

**Dataset and Source Evaluation** 

For this analysis, I used the [Fjestul World Cup Database](https://github.com/jfjelstul/worldcup/tree/master), a public research database created by political scientist Joshua Fjestul, Ph.D. The repository contains structured FIFA World Cup data in CSV format, including tournaments, standings, teams and match results from every men’s and women’s World Cup between 1930 and 2022\. 

I specifically used the “tournament\_strandings.csv” dataset because it records the final placement of each national team in every tournament. Since semifinalists finish within the top four positions, this dataset allowed me to track which countries consistently reached the latter stages of the competition. 

Although the dataset is not officially published by FIFA itself, it is transparent, publicly documented, and widely reusable for research projects. One challenge with historical soccer data is that political changes affect national teams over time. For example, the dataset separated “West Germany" and “Germany” into different categories. To avoid artificially splitting Germany’s historical record, I merged West Germany and Germany into a single category in the cleaned analysis sheet. 

Another challenge was that the dataset included both men’s and women’s World Cups. Since the women’s tournament began much later and has historically involved different competitive dynamics, I filtered the dataset to include only men’s World Cup tournaments to maintain methodological consistency. 

A final limitation is that semifinal appearances alone cannot fully explain football dominance. The dataset measures outcomes, but not the social, political, or economic factors that produce them. 

**Data Analysis Process** 

The cleaning process involved: 

- Filtering the dataset to include only men’s World Cups   
- Merging “West Germany” into “Germany”  
- Creating a continent column for each national team   
- Grouping tournaments into decades (1930s, 1950s, etc)

Using pivot tables, I created two separate analyses. 

The first pivot table counted the number of semifinal appearances for each country. This allowed me to rank countries by sustained World Cup success. 

<img width="218" height="576" alt="Screenshot 2026-07-06 at 12 49 13 AM" src="https://github.com/user-attachments/assets/3b6446ae-21bb-4cdb-a0fd-806e86357a57" />

The second pivot table grouped semifinal appearances by continent and decade. This revealed how football dominance has shifted geographically over time. 

<img width="851" height="533" alt="Screenshot 2026-07-06 at 12 50 34 AM" src="https://github.com/user-attachments/assets/05f42ebe-8a70-4ae6-9905-b293cf6fc4b9" />


Google Sheets file: [https://docs.google.com/spreadsheets/d/1uT2cWT3bcFozQQ25Qcv4dXQjXV2Wa7MSgvOGUgLZlD4/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1uT2cWT3bcFozQQ25Qcv4dXQjXV2Wa7MSgvOGUgLZlD4/edit?usp=sharing)

**Visualization 1: Countries with the most World Cup semifinal appearances** 

Germany leads all nations with 13 semifinal appearances, followed by Brazil with 11\. Italy, France, and Argentina also appear consistently among the tournament’s strongest performers. 

The chart also highlights countries that repeatedly reached the latter stages without necessarily winning many championships. The Netherlands reached the semifinals five times despite never winning the World Cup. Croatia, despite becoming an independent country only after the breakup of Yugoslavia, has already reached the semifinals three times. 

The rankings suggest that sustained World Cup success is concentrated among a relatively small number of countries, most of them European or South American. 

<img width="600" height="371" alt="Countries with the most World Cup semifinal appearances" src="https://github.com/user-attachments/assets/452ffa67-be09-42f9-acd4-af8472114cbb" />

**Visualization 2: World Cup semifinal appearances by continent and decade** 

Europe dominates semifinal appearances in nearly every decade of World Cup history. South America consistently appears as the second strongest region, especially during the earlier tournaments.

Africa, Asia and North America appear far less frequently. Morocco’s 2022 semifinal appearance represented a historic breakthrough for Africa, becoming the first African national to reach the final four. The chart also suggests that Europe’s dominance intensified in the modern era of the tournament. During the 1990s and 2010s, European nations occupied the overwhelming majority of semifinal positions. 

<img width="600" height="371" alt="World Cup semifinal appearances by continent and decade" src="https://github.com/user-attachments/assets/eed6fa45-c7c8-4963-9188-77d4895a34f7" />

**Ethical Concerns and Limitations**

This project has several important limitations. 

First, semifinal appearances do not perfectly measure football quality. Tournament formats have changed significantly since 1930, and earlier World Cups included fewer participating nations, making semifinal qualification statistically earlier.

Second, soccer history is deeply shaped by politics, economics, and colonial legacies. European dominance may reflect unequal access to wealth, infrastructure, professional leagues, and youth development systems rather than purely athletic superiority. 

Finally, this dataset cannot explain why certain regions dominate. Additional reporting would be needed to investigate factors such as domestic league strength, migration of players, youth academies, investment in sports, and historical geopolitical advantages.

**Conclusion**

Looking beyond championships reveals a broader story about consistency and long-term soccer power. Germany, Brazil, Italy, France and Argentina have repeatedly reache the highest levels of international competition across nearly a century of World Cup history. 

At the same time, the data demonstrates how geographically concentrated elite soccer remains. Europe and South America overwhelmingly dominate semifinal appearances, while breakthroughs from Africa and Asia are rare and recent. 

