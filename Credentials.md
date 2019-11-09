Usernames, passwords, webhook URLs, or any other sensitive data are recommended to be protected and not be stored as clear text anywhere. The recommended approach is to use store them using the `Jenkins credentials` and refer to those credentials when necessary.

The process of creating a `Jenkins credentials` is the following:
- go to `Credentials` -> `System` -> `Global credentials`

![Go to credentials](https://github.com/valentinabojan/jenkins-pipeline-workshop/blob/master/images/credentials/go-to-credentials.png)

- click `Add Credentials`
- select a credential type (eg. `Secret text` for a webhook URL)
- add an `ID` and a `Description` for it

![Create new credential](https://github.com/valentinabojan/jenkins-pipeline-workshop/blob/master/images/credentials/create-new-credential.png)

- save the credential

