Assuming you have completed [the previous step](./Generating-a-CSR), you can now generate a production CSID.

Remember to use the `binarySecurityToken` and `secret` from the last response as your username and password respectively.

```rb
# Extract values from the previous request
username = response["binarySecurityToken"]
password = response["secret"]
compliance_request_id = response["requestID"]

# Construct a client with the username and password
client = ZATCA::Client.new(username: username, password: password)

# Send the request to ZATCA
response = client.issue_production_csid(compliance_request_id: compliance_request_id)
```

Response will look like so:
```rb
# =>
{
  "requestID"=>1111,
  "tokenType"=>"http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-x509-token-profile-1.0#X509v3",
  "dispositionMessage"=>"ISSUED",
  "binarySecurityToken"=>"REDACTED",
  "secret"=>"REDACTED"
}
```