|Atlassian Connect|Converter|Feasible|Comment|
|-----------------|---------|--------|-------|
|Authentication with JWT|UNTESTED|YES|Plugin does not have a dedicated account for representing their permissions. It is intended because each account will eat up one licenses. REST API calls are authenticated in a web filter.|
|Conditions|PARTIAL|YES|Only supports remote conditions.|
|Context parameters|UNTESTED|YES||
|Licensing|UNSUPPORTED|UNKNOWN||
|Hosted data storage|UNSUPPORTED|YES||
|Automatically update|UNSUPPORTED|NO|JIRA Server does not allow automatically update a plugin.|
|Life cycle|PARTLY|UNKNOWN|It seems that JIRA does not provide uninstalled event.|
|Plugin information|YES|YES|Vendor, description, etc.|
|Page|YES|YES||
|Web Item|YES|YES||
|Web Panel|YES|YES||
|Web Section|YES|YES||
|Webhook|UNSUPPORTED|YES|Server can register itself using Webhook API.
|Daskboard items|UNSUPPORTED|YES||
|Entity property|UNSUPPORTED|YES||
|Project Admin Tab Panel|UNSUPPORTED|YES||
|Reports|UNSUPPORTED|UNKNOWN||
|Search Request View|UNSUPPORTED|YES||
|Tab Panel|UNSUPPORTED|UNKNOWN||
|Workflow Post Function|UNSUPPORTED|UNKNOWN||
|JavaScript|UNTESTED|UNKNOWN|Atlassian Connect's JavaScript files are reused.|