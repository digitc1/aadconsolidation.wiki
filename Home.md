# Azure AD Consolidation

## Introduction
The purpose of this project is to migrate all the subscriptions owned by the European Commission and Executive Agencies to a single tenant in order to facilitate the management and governance of the accounts.
A high level presentation can be found in [the Teams of the Cloud Community of Practice of the European Institutions](https://teams.microsoft.com/l/message/19:7f980788d4e642b8923a6f27c22d9fb7@thread.tacv2/1624962447678?tenantId=b24c8b06-522c-46fe-9080-70926f8dddb1&groupId=16a3fbb8-bd15-4152-a48c-8be748fb08e0&parentMessageId=1624962447678&teamName=GRP-Cloud%20Community%20of%20Practice&channelName=Security%20and%20Data%20Protection&createdTime=1624962447678)

## Code Repository
The code repository contains 2 files:
* source.sh
* target.ps1

The first one, source.sh, is a cli script intended to be run on the source account which will create an archive containing all the information to be transferred. This archive can then be downloaded and uploaded to the destination account.

The second one, target.ps1, is a PowerShell script intended to be run on the target account which will recreate all the Azure assets existing in the source account based on the information provided by the shared archive.

## Procedure

### Source account
In the source account, open a new shell session and ensure the Azure Shell is using cli.

![This is a alt text.](https://github.com/digitc1/aadconsolidation/blob/main/images/open-cli.png "Picture showing how to open Azure CLI.")

If the Azure Shell uses PowerShell by default, click on the switch button to switch to Azure CLI.

![This is a alt text.](https://github.com/digitc1/aadconsolidation/blob/main/images/switch-cli.png "Picture showing how to switch to Azure CLI.")

In Azure CLI, run the following code:

```
# TODO: Replace with actual url
curl http://some.url --output script.sh
chmod +x script.sh
./script.sh
rm script.sh
```

Once the script completed, click on the download button and enter the name "aadmigration.tar.gz" to download the archive containing all the information related to your account. This archive must be kept carefully as it will be the only way to recover all the information related to the old account (RBAC, applications, ...).

![This is a alt text.](https://github.com/digitc1/aadconsolidation/blob/main/images/download.png "Picture showing how to download files.")

![This is a alt text.](https://github.com/digitc1/aadconsolidation/blob/main/images/download2.png "Picture showing how to download files.")

![This is a alt text.](https://github.com/digitc1/aadconsolidation/blob/main/images/download3.png "Picture showing how to download files.")

### Target account
In the source account, open a new shell session and ensure the Azure Shell is using PowerShell.

![This is a alt text.](https://github.com/digitc1/aadconsolidation/blob/main/images/open-cli.png "Picture showing how to open Azure Shell.")

If the Azure Shell uses CLI by default, click on the switch button to switch to Azure PowerShell.

![This is a alt text.](https://github.com/digitc1/aadconsolidation/blob/main/images/switch-shell.png "Picture showing how to switch to Azure Shell.")

Upload the archive created by running the script on the source account

In Azure Shell, run the following code:

```
# TODO: Replace with actual url
Invoke-WebRequest -URI http://some.url -OutFile script.ps1
./script.ps1
rm script.ps1
```

## Frequently Asked Questions
Check our [Frequently Asked Questions](https://github.com/digitc1/aadconsolidation/blob/main/faq.md) for additional information.

## Contribute
These scripts have been created by European Commission (DIGIT) and Microsoft and are intended to be used by the European Commission only.

To contribute to the code, contact DIGIT CLOUD VIRTUAL TASK FORCE functional mailbox.
