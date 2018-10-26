`CCO.Utilities.WriteDebug(string location, string message) `  
*location*: where is this log coming from  
*message*: what needs to be logged  

`CCO.Utilities.WriteDebug("MIN_MyNewMethod", "My state is: " + myState.toString());`   

The resulting log can be found in `\Innovator\Server\temp` in a file with the same name as your location. So in this case "MIN_MyNewMethod.log"