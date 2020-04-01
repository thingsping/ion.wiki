The file createcredentials.py can be used to create credentials. 
        
`run python3 createcredentials.py. `

This Will create credentials for input devices idev1 to idev8 and output devices odev1 to odev8. 

These credentials are directly inserted into the database. 

After running this script, open mongodb and run the commands:
 `
mongo 
use thingspingion
db.credentials.find
`

You should now see all the entries:

`> db.credentials.find()`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8ab3"), "DevId" : "Idev1", "Key" : "keyIdev1", "Name" : "PIR1", "Type" : "PIR Motion Sensor", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8ab4"), "DevId" : "Idev2", "Key" : "keyIdev2", "Name" : "TemperatureSensor1", "Type" : "DHT11", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8ab5"), "DevId" : "Idev3", "Key" : "keyIdev3", "Name" : "LightSensor1", "Type" : "LightSensor", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8ab6"), "DevId" : "Idev4", "Key" : "keyIdev4", "Name" : "WaterLevel1", "Type" : "Water Level", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8ab7"), "DevId" : "Idev5", "Key" : "keyIdev5", "Name" : "TiltSensor1", "Type" : "Tilt Sensor", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8ab8"), "DevId" : "Idev6", "Key" : "keyIdev6", "Name" : "SoilSensor1", "Type" : "Soil Sensor", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8ab9"), "DevId" : "Idev7", "Key" : "keyIdev7", "Name" : "GasSensor1", "Type" : "Gas Sensor", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8aba"), "DevId" : "Idev8", "Key" : "keyIdev8", "Name" : "SmokeSensor1", "Type" : "Smoke Sensor", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8abb"), "DevId" : "Odev1", "Key" : "keyOdev1", "Name" : "Exhaust Fan#1", "Type" : "Exhaust Fan", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8abc"), "DevId" : "Odev2", "Key" : "keyOdev2", "Name" : "Fan1", "Type" : "Fan", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8abd"), "DevId" : "Odev3", "Key" : "keyOdev3", "Name" : "Buzzer1", "Type" : "Buzzer", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8abe"), "DevId" : "Odev4", "Key" : "keyOdev4", "Name" : "Light1", "Type" : "Light", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8abf"), "DevId" : "Odev5", "Key" : "keyOdev5", "Name" : "Light2", "Type" : "Light", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8ac0"), "DevId" : "Odev6", "Key" : "keyOdev6", "Name" : "LCD1", "Type" : "2 Line LCD", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8ac1"), "DevId" : "Odev7", "Key" : "keyOdev7", "Name" : "Sms1", "Type" : "SMS Gateway", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8ac2"), "DevId" : "Odev8", "Key" : "keyOdev8", "Name" : "Left Music Player", "Type" : "Music Player", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8ac3"), "DevId" : "Odev9", "Key" : "keyOdev9", "Name:" : "Right Music Player", "Type" : "Music Player", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8ac4"), "DevId" : "Odev10", "Key" : "keyOdev10", "Name" : "Pump1", "Type" : "Pump", "Owner" : null }`
`{ "_id" : ObjectId("5e845e077a3401dedf7c8ac5"), "DevId" : "PiPlayer_1", "Key" : "keyPiPlayer_1", "Name" : "PiPlayer_1", "Type" : "MediaPlayer", "Owner" : null }`
