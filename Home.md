# Welcome to the RandomPipe wiki!
### To install RandomPipe on your Personal Computer or on  Distant server, follow this steps:
1. clone the repository:
`git@github.com:gilloug/RandomPipe.git`
2. Update the secets in secrets.json
`{
    "API_KEY": "",
    "APP_URL": "",
    "DEVELOPER_KEY": "",
    "SECRET_KEY": ""
}`
3. Update docker-compose.yml with your settings (add traefik for example)
4. Run docker-compose up -d

The docker-compose contain RandomPipe and the mongodb database, no need to create one.
