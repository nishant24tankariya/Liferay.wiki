## Function with API call using basic authentication method

```javascript
function getPaymentStatus(srNumber) {
  var url = "https://dcsoafmwprod.dubaichamber.com/DCCICreateSR/GETSRSummaryRest/getSRSummary";
  
  var headers = {
    "access_token": "Basic RUFJVVNFUlBST0Q6S2luZyM3NkFkIzky",
    "Content-Type": "application/json"
  };
  
  var requestBody = {
    body: {
      ProcessName: "DC Get SR Summary Mob App WF",
      IncomingHierarchy: {
        MessageId: "123456",
        IntObjectName: "DCGetSRSummaryIO",
        MessageType: "Integration Object",
        IntObjectFormat: "Siebel Hierarchical",
        ListOfDCGetSRSummaryIO: {
          "Service Request": {
            CSN: "",
            "SR Number": srNumber
          }
        }
      },
      AppId: "IT"
    }
  };
  
  var options = {
    "method": "post",
    "headers": headers,
    "payload": JSON.stringify(requestBody)
  };
  
  try {
    var response = UrlFetchApp.fetch(url, options);
    var json = JSON.parse(response.getContentText())
    return json.SiebelMessage?.["Service Request"][0]?.Status
  } catch (error) {
    return error.toString();
  }
}

```