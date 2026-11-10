---
title: Get proofs
deprecated: false
hidden: false
metadata:
  robots: index
---
# Get changed proofs

If you like to synchronize the proofs e.g. to persist the data in the erp system you should use our getChangedProofs-API. The logic of your program could look like this:

* call getChangedProofs
* persist the data of the response (create or update the proof, or delete it if the eventType is DELETE)
* check if the isComplete-Flag is true
* if yes call acknowledgeGetChangedProofs with the syncId given in getChangedProofs
* if no call getChangedProofs again

Ok and now let's do that in detail with some sample calls. So as I said first we call getChangedProofs.

| Technique | Documentation                                                                                                                                                                                                                                                                                                                                                                                                                       |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| REST      | <Anchor target="_blank" href="https://rz3.aeb.de/test2bsm/swagger/#/O%26P/getChangedProofs">getChangedProofs</Anchor>                                                                                                                                                                                                                                                                                                               |
| SOAP      | <Anchor target="_blank" href="https://rz3.aeb.de/test2bsm/servlet/bf/OriginAndPreferencesBF?WSDL">Origin\&PreferencesBF (WSDL)</Anchor> \|<br /><Anchor target="_blank" href="https://rz3.aeb.de/test2bsm/servlet/bf/doc/OriginAndPreferencesBF/de/aeb/xnsg/onpintegration/bf/onp/IOriginAndPreferencesBF.html#getChangedProofs(de.aeb.xnsg.onpintegration.bf.onp.GetChangedProofsRequestDTO)">getChangedProofs (Java Doc)</Anchor> |

```json
{
  "clientSystemId": "ERP_SYSTEM_ID",
  "clientIdentCode": "AEB_TEST_CLIENT",
  "userName": "user",
  "resultLanguageIsoCodes": [
    "en"
  ]
}
```
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:de.aeb.xnsg.onpintegration.bf.onp">
    <soapenv:Header/>
    <soapenv:Body>
        <urn:getChangedProofs>
            <request>
                <clientIdentCode>AEB_TEST_CLIENT</clientIdentCode>
                <clientSystemId>ERP_SYSTEM_ID</clientSystemId>
                <resultLanguageIsoCodes>EN</resultLanguageIsoCodes>
                <userName>user</userName>
            </request>
        </urn:getChangedProofs>
    </soapenv:Body>
</soapenv:Envelope>
```

The answer of this call could then look like this.

```json
{
  "hasErrors": false,
  "hasOnlyRetryableErrors": false,
  "hasWarnings": false,
  "messages": [],
  "syncId": "12",
  "isComplete": true,
  "proofs": [
    {
      "businessObjectId": "4711",
      "eventType": "UPDATE",
      "proof": {
        "client": "AEB_TEST_CLIENT",
        "orgUnit": "1000",
        "supplierNo": "SUP-100",
        "proofType": "LTSD",
        "validFrom": "2026-01-01",
        "validTo": "2026-12-31",
        "proofNo": "PROOF-0001",
        "status": "2",
        "statusDate": "2026-02-10",
        "globalProof": "0",
        "preferenceStatus": "1",
        "checked": "1",
        "completelyChecked": "1",
        "checkedBy": "user",
        "checkedOn": "2026-02-10",
        "isLogicalDeleted": false,
        "items": [
          {
            "materialNo": "MAT-1",
            "supplierMaterialNo": "S-MAT-1",
            "status": "2",
            "preferenceStatus": "1",
            "commodityCode": "84185011",
            "nonPreferentialOrigin": "DE",
            "preferentialOrigin": "CE",
            "cumulation": "1",
            "negativeValue": 12.5,
            "homeCurrency": "EUR",
            "checked": "1"
          }
        ]
      }
    },
    {
      "businessObjectId": "4712",
      "eventType": "DELETE"
    }
  ]
}
```
```xml
<?xml version="1.0" encoding="UTF-8"?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:getChangedProofsResponse xmlns:ns2="urn:de.aeb.xnsg.onpintegration.bf.onp">
            <result>
                <hasErrors>false</hasErrors>
                <hasOnlyRetryableErrors>false</hasOnlyRetryableErrors>
                <hasWarnings>false</hasWarnings>
                <syncId>12</syncId>
                <isComplete>true</isComplete>
                <proofs>
                    <businessObjectId>4711</businessObjectId>
                    <eventType>UPDATE</eventType>
                    <proof>
                        <client>AEB_TEST_CLIENT</client>
                        <orgUnit>1000</orgUnit>
                        <supplierNo>SUP-100</supplierNo>
                        <proofType>LTSD</proofType>
                        <validFrom>2026-01-01</validFrom>
                        <validTo>2026-12-31</validTo>
                        <proofNo>PROOF-0001</proofNo>
                        <status>2</status>
                        <isLogicalDeleted>false</isLogicalDeleted>
                        <items>
                            <materialNo>MAT-1</materialNo>
                            <commodityCode>84185011</commodityCode>
                            <nonPreferentialOrigin>DE</nonPreferentialOrigin>
                            <preferentialOrigin>CE</preferentialOrigin>
                            <negativeValue>12.5</negativeValue>
                            <homeCurrency>EUR</homeCurrency>
                        </items>
                    </proof>
                </proofs>
                <proofs>
                    <businessObjectId>4712</businessObjectId>
                    <eventType>DELETE</eventType>
                </proofs>
            </result>
        </ns2:getChangedProofsResponse>
    </S:Body>
</S:Envelope>
```

As you can see the isComplete is set to true and the syncId is 12. The response contains one entry per changed proof:

| Field            | Description                                                          |
| ---------------- | -------------------------------------------------------------------- |
| businessObjectId | ID of the proof in AEB Origin & Preferences                          |
| eventType        | Type of the change: `CREATE`, `UPDATE` or `DELETE`                   |
| proof            | The complete proof including all its items. Not filled for `DELETE`. |

Please note: the proof is always delivered completely (header and all items), not only the changed parts. For `DELETE` only the businessObjectId and the eventType are returned, so delete the proof in your system based on the businessObjectId you stored before.

So let's do the acknowledge-API call.

| Technique | Documentation                                                                                                                                                                                                                                                                                                                                                                             |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| REST      | [acknowledgeGetChangedProofs](https://rz3.aeb.de/test2bsm/swagger/#/O%26P/acknowledgeGetChangedProofs)                                                                                                                                                                                                                                                                                    |
| SOAP      | [Origin\&PreferencesBF (WSDL)](https://rz3.aeb.de/test2bsm/servlet/bf/OriginAndPreferencesBF?WSDL)<br />[acknowledgeGetChangedProofs (Java Doc)](https://rz3.aeb.de/test2bsm/servlet/bf/doc/OriginAndPreferencesBF/de/aeb/xnsg/onpintegration/bf/onp/IOriginAndPreferencesBF.html#acknowledgeGetChangedProofs\(de.aeb.xnsg.onpintegration.bf.onp.AcknowledgeGetChangedProofsRequestDTO\)) |

```json
{
  "clientSystemId": "ERP_SYSTEM_ID",
  "clientIdentCode": "AEB_TEST_CLIENT",
  "userName": "user",
  "syncId": "12",
  "resultLanguageIsoCodes": [
    "en"
  ]
}
```
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:de.aeb.xnsg.onpintegration.bf.onp">
    <soapenv:Header/>
    <soapenv:Body>
        <urn:acknowledgeGetChangedProofs>
            <request>
                <clientIdentCode>AEB_TEST_CLIENT</clientIdentCode>
                <clientSystemId>ERP_SYSTEM_ID</clientSystemId>
                <resultLanguageIsoCodes>EN</resultLanguageIsoCodes>
                <userName>user</userName>
                <syncId>12</syncId>
            </request>
        </urn:acknowledgeGetChangedProofs>
    </soapenv:Body>
</soapenv:Envelope>
```

If you now call the getChangedProofs-API again no data will return.
