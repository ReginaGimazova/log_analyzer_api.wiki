1. In terminal: go to log_analyzer/log_analyzer_api
`cd log_analyzer/log_analyzer_api`

2. Run app throw pm2
`pm2 start ecosystem.config.js --env production`

pm2 run app on http://localhost:8080, nginx - proxyfy server for localhost

Useful: https://pm2.keymetrics.io/docs/usage/application-declaration