This is Tackle trying to make a list so it's not rattling around in his brain making him crazy.

```mermaid
flowchart TB
    AdminToApp["Admin to own app"]
    LocalDev["Local dev setup"]
    SlackApis["Slack APIs"]
    OneOffEvents["One off events"]
    ReleasePlease["Release Automation"]
    AuthSso["Map/API on Auth"]
    UpdateDeploys["Update Map/API deployment"]
    Homepage[Homepage]
    Dependencies["Dependencies\nDependabot"]

    AdminToApp --> OneOffEvents
    LocalDev --> OneOffEvents
    LocalDev --> Homepage
    LocalDev --> ReleasePlease
    OneOffEvents --> AuthSso
    AuthSso --> UpdateDeploys
    UpdateDeploys --> Dependencies
```
