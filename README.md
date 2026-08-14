# the_naughty_list
The Internet IPv4 Naughty List

This is a repository of cidr blocks that have hosted attacks against my personal website.  i update the list locally every day (and yes, there are on average 10-20 new blocks added each day), and will push the deltas to this repo as time permits.

feel free to fork this repo for updating your firewall rules or doing research to catch these nefarious actors.  i do not accept PRs against this repo, so don't bother.

and shame on all of the hosting companies that allow these scofflaws to do what they do.

IF you are a host of any of these cider blocks in the list, i will only see to removing you from the list, once you have meticulously explained how you are going to prevent future attacks from originating from your infrastructure.  short of that, you just prove why you're on this list to begin with.

# Notes on Files

block is a consolidated listing that collapses overlapping or contiguous blocks into larger blocks to simplify firewall configuration

block.sql and block.txt are the table schema and csv exported data for the block table

country.sql and country.txt are the table schema and csv exported data for the country table (allows FK enforcement of the country column in block table)

naughty-list.sql is the mysql_dump of the entire database
