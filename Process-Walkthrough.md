  Welcome to the Process Walkthrough for my Independent Study on the NFL Draft!  The goal of my project is to use NFL and College Football data to learn about drafting tendencies of NFL Teams and to attempt to predict NFL success using pre-draft metrics.

**Finding the Data**

There are many sources for College Football and NFL player statistics, but most require you to search for individual players and will only provide tables of aggregated season data.  I chose [Pro Football Reference](http://www.pro-football-reference.com/) and [College Football Reference](http://www.sports-reference.com/cfb/) for several reasons.  First, I can aggregate over many seasons using the Player Game Finder Tool.  In addition because the sites are linked there are no discrepancies in player name between college and NFL data.  (e.g. Andy Dalton is not 'Andrew' in 1 and 'Andy' in another).  Finally, their identical framework allowed me to scrape data from them using the same function.

Using the 'Player Game Finder' tool, I was able to generate six tables which contained all my game data.  The tables are NFL Passing, NFL Rushing, NFL Receiving, College Passing, College Rushing, College Receiving.  Both websites have a button to export tables as csv files, but you can only export 1 page at a time.  Each of these tables was many pages long, the longest being the College Receiving table at 131 pages.  Scraping was necessary.

**Scraping the Data**



  