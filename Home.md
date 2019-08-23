# Welcome to the bruteforce wiki!

## Simple introduction to the basics of git
[https://rogerdudler.github.io/git-guide/index.de.html](https://rogerdudler.github.io/git-guide/index.de.html)

## SQL Commands to perform statistical queries

* Number of records/rows in a table:

`select count(*) from <table_name>;`

* Entries (IP addresses) in table _hosts_ with missing nmap scan:

`select ipAddr from hosts where nmap is null or nmap="";`

* Entries in table _hosts_ with invalid nmap XML:

`select ipAddr from hosts where nmapInvalid=1;`

* SSH: Most frequently used user names for SSH connection attemps:

`select user as User,count(user) as Anzahl from ssh_logs group by user order by Anzahl desc limit 10;`

* Apache: Scripts requested from server which could not be found:

`select script as Skript, count(*) as Anzahl from apache_logs group by script order by Anzahl desc limit 10;`

