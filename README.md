# IPL-ANALYSIS-2008---2025
🏏 IPL Analysis Dashboard (2008 – 2025) | (Power BI Project)

📘 Project Overview

This Power BI project provides an interactive visualization and detailed analysis of IPL (Indian Premier League) seasons from 2008 to 2025.
It highlights team performances, player statistics, and season outcomes, allowing cricket fans, analysts, and management professionals to explore insights interactively.
The report captures the journey of IPL teams, identifying top-performing teams, players, and milestones such as total sixes, fours, matches, and centuries.



🎯 Project Objectives

To visualize IPL team and player performance trends from 2008–2025.
To identify champions and runner-ups for each season.
To analyze Orange Cap (top scorer) and Purple Cap (top wicket-taker) winners.
To showcase batting milestones — total sixes, fours, centuries, and half-centuries.
To provide a comprehensive points table view for each season.
To create a clean, interactive, and easy-to-navigate Power BI dashboard for insights.



🧭 Dashboard Summary

🏠 Dashboard: IPL Overview (2008–2025)

This is the main summary dashboard, offering a complete picture of the IPL season (selected via slicer).
Key Highlights:
Season Filter (Dropdown): Select any IPL season (2008–2025).
Champion & Runner-Up Display: Shows the season’s winner and runner-up with team logos.
Overall Metrics (KPIs):

Total 6’s: 1261
Total 4’s: 2175
Total Matches: 61
Total Teams: 10
Centuries: 14
Half Centuries: 128
Total Venues: 13



🧢 Orange Cap Stats (Batting Leader)

Displays the top run-scorer of the season.

Field	Value

Player Name	V. Kohli
Total Runs	741
Team	Sunrisers Hyderabad
Insight:
Virat Kohli dominated the 2024 season with 741 runs — earning the Orange Cap.



🎯 Purple Cap Stats (Bowling Leader)

Shows the top wicket-taker of the season.

Field	Value

Player Name	H. V. Patel
Total Wickets	24
Team	Punjab Kings
Insight:
Harshal Patel took 24 wickets, securing the Purple Cap for his exceptional performance.


💥 Batting Milestones Section

Total Fours:
Player: Yudhvir Singh
Total Fours: 2000+
Team: Sunrisers Hyderabad
Total Sixes:
Player: Yudhvir Singh
Total Sixes: 1000+

Team: Sunrisers Hyderabad
Insights:
Yudhvir Singh led in both boundary and six-hitting stats, showcasing explosive batting across the season.



📊 Points Table (2024 Season Example)

Displays team performance in a structured table format.

Rank	Team Name	Played	Won	Lost	Points

🥇	Kolkata Knight Riders	14	11	3	22
🥈	Rajasthan Royals	15	9	6	18
🥉	Sunrisers Hyderabad	16	9	7	18
4️⃣	Chennai Super Kings	14	7	7	14
5️⃣	Delhi Capitals	14	7	7	14
6️⃣	Lucknow Super Giants	14	7	7	14
7️⃣	Royal Challengers Bangalore	15	7	8	14
8️⃣	Gujarat Titans	12	5	7	10
9️⃣	Punjab Kings	14	5	9	10
🔟	Mumbai Indians	14	4	10	8


Insight:
🏆 Kolkata Knight Riders (KKR) became the 2024 IPL Champions, while Sunrisers Hyderabad finished as the Runner-Up.


⚙ Tools & Technologies Used

Category	Tools/Technologies

Data Visualization	Microsoft Power BI
Data Source	IPL Dataset (2008–2025) – CSV/Excel
Data Modeling	Power Query Editor, DAX Measures
Interactivity	Filters, Slicers, Cards, Drill-throughs
Visuals Used	KPI Cards, Images, Tables, Filters, Buttons
Design Features	Custom team logos, Background themes, Responsive layout



🧮 Key DAX Measures

Some custom DAX calculations used:
Total Matches = COUNTROWS(Matches)
Total Runs = SUM(Batting[Runs])
Total Wickets = SUM(Bowling[Wickets])
Orange Cap Runs = MAX(Batting[Total Runs])
Purple Cap Wickets = MAX(Bowling[Total Wickets])
Total Points = (Wins * 2) + (NR * 1)



📈 Insights Generated

🏆 Champion Team: Kolkata Knight Riders (KKR)
🥈 Runner-Up: Sunrisers Hyderabad

🔸 KKR showed dominant form, winning 11 out of 14 matches.
🔸 Virat Kohli scored 741 runs, maintaining excellent consistency.
🔸 Harshal Patel led with 24 wickets, showing strong bowling control.
🔸 Yudhvir Singh’s stats in both sixes and fours indicate power-hitting dominance.
🔸 IPL continues to be a data-rich sports league, offering deep analytical potential.



🧰 Project Highlights

✅ Covers IPL seasons from 2008–2025
✅ Season-wise dropdown filter
✅ Champion & Runner-up visualization
✅ Orange Cap and Purple Cap highlights
✅ Team-wise and player-wise breakdown
✅ Attractive color-coded visuals with team branding
✅ Perfect for portfolio or HR data visualization showcase



🚀 How to Use

1. Open the Power BI .pbix file.
2. Use the season dropdown to explore different IPL seasons.
3. Review the champion, runner-up, and key stats.
4. Check the points table for detailed team performance.
5. Analyze player stats (Orange & Purple Cap sections).
6. Export visuals or insights for reporting.



📁 Suggested Folder Structure for GitHub

IPL-Analysis-2008-2025/
│
├── README.md
├── Dataset/
│   └── IPL_Data_2008_2025.xlsx
├── PowerBI_Report/
│   └── IPL_Analysis_2008_2025.pbix
├── Screenshots/
│   ├── Overview.png
│   ├── Points_Table.png
│   ├── OrangeCap_Stats.png
│   ├── PurpleCap_Stats.png
│   └── Champions_Section.png
└── Documentation/
    └── Project_Details.pdf







    
