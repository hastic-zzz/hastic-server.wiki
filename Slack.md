Hastic can send alerts to Slack via [Web API](https://prometheus.io/docs/alerting/alertmanager/).
You need to set the following variables in [config.json](https://github.com/hastic/hastic-server/wiki/Configuration):
- `HASTIC_ALERT_TYPE=slack`
- `HASTIC_SLACK_API_TOKEN=xoxb-54309684609-1647159624051-nvrG4vVMCapH1aFwcgAja5TI`
- `HASTIC_SLACK_NOTIFICATION_CHANNEL=hastic_notifications`

## Getting token

- Create a [Slack app](https://api.slack.com/apps?new_app=1)
- Click the `OAuth & Permissions` tab in the left sidebar
- Below `Bot Token Scopes`, select the scopes you need. Then click `Add an OAuth Scope`.
  - `chat:write` (required) - for sending notification
  - `files:write` (optional) - for attaching images to notifications
- Copy token from `Bot User OAuth Access Token`

## Adding bot to channel

- go to channel you want to get alerts to
- open right-side `Details` pane
- click `More`
- click `Add apps`
- selected the app created at the previous paragraph

![image](https://user-images.githubusercontent.com/1989898/105010942-647fa280-5a4d-11eb-9fd8-c33dbe231d71.png)

See [article in Slack documentation](https://slack.com/intl/en-ru/help/articles/115005265703-Create-a-bot-for-your-workspace) for more info