# MySQL Database Performance Monitoring 


From MySQL Enterprise Monitor, you can see some basic stuff 
- Database availability 
- Connections : How many connections are being handled and see spikes 
- Query Response Time Index (QRTI) 
	- This may be useful 


## Monitor - Query Response Time Index (QRTi)

Query response time is how long it takes MySQL to execute a query 
- A "QRTI" value of 0.00 is a sign that target query is problematic - this is considered "UNACCEPTABLE" and should be an immediate red flag 
- This is controlled via a configuration `QRTi Threshold` (100 ms by default)


# REFERENCE
* Performance Tuning with MySQL Query Analyzer, https://www.youtube.com/watch?v=pjRTLPeUOug
* Query Response Time, https://www.oreilly.com/library/view/efficient-mysql-performance/9781098105082/ch01.html 
* QRTi, https://dev.mysql.com/doc/mysql-monitor/8.0/en/mem-features-qrti.html

