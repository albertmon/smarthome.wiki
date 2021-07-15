How to let domoticz speak notifications - On event, let Rhasspy speak a notification  

In this How to you learn how to let your Rhasspy speak a notification of Domoticz.  
What you need:  
Your Rhasspy url e.g. http://localhost  
Your Rhasspy port: default 12101  
The api call: /api/text-to-speech  
**NOTE**:  
> Rhasspy is probably running in a Docker container.  
> To be able to call the Rhasspy API, be sure that the Rhasspy port is exposed by the Docker run command parameter `-p 12101:12101`  


1. In Domoticz goto `Setup > Settings > Notifications`  
2. Goto the part labeled: `CUSTOM HTTP/ACTION`  
    * In field `URL/Action` enter URL:Port apicall. E.g.: `http://localhost:12101/api/text-to-speech`
    * In field `POST Data`: enter `#MESSAGE`
    * In field `POST Content-Type`: enter `text/plain`

To create a spoken notification:
1. Click on `NOTIFICATION` of switch or sensor
2. Add a notification:
    1. Enter your notification parameters: `Type:`, `When:`, `Value:`, `Priority:`  	
    2. In field `Custom Message`: enter your text to speak. E.g.: `the tablelamp is witched on`  
    3. In field `Active Systems`: enable ONLY `http`  
