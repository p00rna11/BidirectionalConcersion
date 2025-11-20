# Bidirectional Conversion
<br>
<br>
The <strong> BidirectionalConversion</strong> API provides the conversion mapping value <i><b> Number to Letter</b></i> or <i><b> Letter to Number</b></i>
<br>
<br>
Before tring to run the code in local make sure Anypoint studio and postman intalled in your machine
<br>
To run this code in local download this code from github which is usually zip file so unzip and open it in anypoint studio try running the code in local 
<br>
After successfully running code in local go to postmann and create a new collection set method to <B> POST </B> and paste the following endpoint

http://localhost:8081/api/BidirectionalConversion

Following is the example of <i>Request Payload</i> body Make sure to select body and select type <i> JSON</i> 
## Letter to Number Request Payload
```json
{
  "letter": "G"
}
```
## Number to Letter Request Payload
```json
{
  "number": 7
}
```

## Number To Letter / Letter To Number Response
```json
{
  "letter":"G",
  "number": 7
}
```


