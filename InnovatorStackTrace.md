In **InnovatorServerConfig.xml** add:  
`<operating_parameter key="SetErrorMessageStackTrace" value="true" /> `
  
Other valuable debug settings are:  

### Debugging code:
```
<operating_parameter key="ServerMethodTempDir" value="C:\Program Files (x86)\Aras\[YOURINSTANCENAME]\Innovator\Server\dll\"/>  
<operating_parameter key="DebugServerMethod" value="true" />  
```
 
This setting will allow you to set a breakpoint in serverside methods using:  
`System.Diagnostics.Debugger.Launch();`  

### Debugging e-mail messages:  
```
<operating_parameter key="email_debug_option" value="file"/>
```

If an e-mail server is not available (for testing purposes) you can enable the e-mail debug option. This setting is already in the config - so just change "disabled_operating_parameter"
