1. In terminal: go to log_analyzer/log_analyzer_api
2. Run `pm2 start ecosystem.config.js --env production`
3. For check that APP run successfully run `pm2 ls`
4. Nginx should listen localhost:[PORT] and proxy API_URL (http://[EC2_endpoint] to localhost)

https://pm2.keymetrics.io/docs/usage/application-declaration