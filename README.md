# Bidirectional Conversion API using MuleSoft and DataWeave
<br>
<br>
The BidirectionalConversion API provides conversion between:
<br>

- <b> Number → Letter</b> 
- <b> Letter → Number</b>
  
This is implemented in MuleSoft using <b> DataWeave</b> transformation logic.

## Prerequisites
Before running the project locally, ensure the following tools are installed:
- Anypoint Studio
- Postman

## Running the Project Locally
<ol> 
  <li>Download the project ZIP from GitHub </li>
  <li>Extract the ZIP file </li>
  <li>Open Anypoint Studio → File → Import → Anypoint Studio project from file system </li>
  <li>Select the extracted folde </li>
  <li>Run the Mule application using: </li>
    <i> Run As → Mule Application </i>
  <br>
  Once the application starts successfully, it will be available at:
  <br>
  <b>http://localhost:8081/api/BidirectionalConversion </b>

</ol>

## Testing the API Using Postman
<ol> 
  <li>Open Postman </li>
  <li>Create a new Collection </li>
  <li>Create a new POST request </li>
  <li>Use this endpoint: </li>
  http://localhost:8081/api/BidirectionalConversion
  <li> Go to <b> Body → raw → JSON</b></li>
</ol>

## Example Request Payloads

### Letter to Number Request Payload
```json
{
  "letter": "G"
}
```
### Number to Letter Request Payload
```json
{
  "number": 7
}
```

## Example Response (For Either Conversion)
```json
{
  "letter":"G",
  "number": 7
}
```


