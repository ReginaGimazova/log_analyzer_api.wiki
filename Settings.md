### change EC2 public DNS
1. Open EC2 instance in terminal
2. Update nginx setting

`cd /etc/nginx/sites_available`

`sudo nano default`

3. Change server_name variable value
4. Update REACT_APP_API_URL variable in Heroku

### Query log file placement
1. Open EC2 instance in terminal
2. Switch to target directory, for example:

`cd /home/ububtu/log_analyzer`

2. Put query_log.sql file
3. Write pass to this file in /home/ububtu/log_analyzer/log_analyzer_api/ecosystem.config.js file, LOG_PATH variables:

`cd /home/ububtu/log_analyzer/log_analyzer_api`

`nano ecosystem.config.js`

### RDS endpoints, user name, password
For update this environment variables:
1. Open EC2 instance in terminal
2. Go to /home/ububtu/log_analyzer/log_analyzer_api directory and open ecosystem.config.js file

`cd /home/ububtu/log_analyzer/log_analyzer_api`

`nano ecosystem.config.js`

3. Change variables and save (variables description you can read in README)