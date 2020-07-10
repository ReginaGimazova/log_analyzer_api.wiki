### If EC2 public DNS changed
1. Open EC2 instance in terminal
2. Update nginx setting

  `cd /etc/nginx/sites_available`

  `sudo nano default`

Change server_name variable value

3. Also you should update REACT_APP_API_URL variable in [Heroku](https://dashboard.heroku.com/apps/query-log-analyzer/settings) 
  * Click on Reveal Config Vars
  * Change REACT_APP_API_URL

### Query log file placement
1. Open EC2 instance in terminal
2. Switch to target directory:

`cd /home/ububtu/log_analyzer`

2. Put query_log.sql file
3. Write pass to this file in /home/ububtu/log_analyzer/log_analyzer_api/ecosystem.config.js file, LOG_PATH variable:

`cd /home/ububtu/log_analyzer/log_analyzer_api`

`nano ecosystem.config.js`

### RDS endpoints, user name, password
For update this environment variables:
1. Open EC2 instance in terminal
2. Go to /home/ububtu/log_analyzer/log_analyzer_api directory and open ecosystem.config.js file

`cd /home/ububtu/log_analyzer/log_analyzer_api`

`nano ecosystem.config.js`

3. Change variables and save (variables description you can read in README)