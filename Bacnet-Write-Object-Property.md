
### Write Object Property Description & Usage

Message properties to be passed to node:

          msg.address = "192.168.0.5" 
          msg.propertyId = 85 
          msg.objectId = { type: 5, instance: 204 } 
          msg.values = [{ type: 9, value: 1 }] 

The best way to get details of your specific bacnet object/device is to gather details from an read-single-device.

![image](https://github.com/user-attachments/assets/85738401-980b-4619-abd8-b143ab178b92)

From the above the follow properties can be found:

**msg.propertyId **
    * This is the 
         
msg.objectId = { type: 5, instance: 204 }; 
msg.values = [{ type: 9, value: 1 }];  