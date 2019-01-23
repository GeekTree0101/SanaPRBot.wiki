# How to use it?

1. Make dash board and project : https://vapor.cloud/ 
2. Fork this repo
3. Hosting your fork repo
4. Deploy application onto vapor.cloud
5. login cloud from CLI
6. print temp logs and got encrypted service token (vapor cloud logs --since=($TIME))
7. post https://<YOUR_SLUG>.vapor.cloud/envirment with token(git & service & slack comment) & body json

ex
```json
{
    "list": [{
             "repo_name": "your listen repository name",
             "channel": "your_slack_channel"
    }],
}
```
