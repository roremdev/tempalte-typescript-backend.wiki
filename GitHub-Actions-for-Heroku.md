### ⚙️ Configuration

For deploying successful to Heroku environment, necessary know **_App Name_**, **_Email_** and get **_Api Key_** from Account Settings in Heroku Dashboard.

> Notes. It is advisable to take care of the sensitive information of your information.

To save your keys and relate them to your repository, you must put the keys in the section Settings > Secrets.

### 📚 Define Workflow

Since GitHub Actions is defined as workflow, you need to write a YML file inside of `.github/workflows`.

```YML
name: Pro

on:
    pull_request:
        types: [closed]
        branches:
            - master

jobs:
    build:
        runs-on: ubuntu-latest
        steps:
            - name: ⚙️ Configure GitHub Actions
              uses: actions/checkout@v2
            - name: 🚀 Heroku deploy
              uses: akhileshns/heroku-deploy@v3.12.12
              with:
                  heroku_api_key: ${{secrets.HEROKU_API_KEY}}
                  heroku_app_name: 'APP_NAME'
                  heroku_email: 'EMAIL'
```