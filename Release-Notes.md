## Release Notes

### 2.0.0

* Changed logger implementation from slf4j-simple to slf4j-log4j12 to avoid a logging implementation class conflict in hub-jira
* Fixed an error causing Test Connection to fail the first time it was run after installation.
* Improved error handling

### 1.1.0

* Fixing authenticated proxies
* Added descriptions to fields

### 1.0.1

* Test connection no longer hangs in certain situation.  

### 1.0.0
* Hub Admin configuration located in the Add-Ons section of an Atlassian product server (i.e. Bamboo or Jira)
* Hub Admin supports configuring the Hub URL, username, and password.
* Hub Admin supports configuring Proxy server settings.
* Requires the Atlassian Plugin SDK version 5.0.13 for development purposes. 