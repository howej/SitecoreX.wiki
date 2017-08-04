## Step 1 - Patch Sitecore configuration to enable token authorisation by using
### Symmetric key signing provider
```xml
<configuration xmlns:patch="http://www.sitecore.net/xmlconfig/">
  <sitecore>
    <settings>
      <setting name="Sitecore.Services.Token.Authorization.Enabled">
        <patch:attribute name="value">true</patch:attribute>
      </setting>
    </settings>
    <api>
      <tokenSecurity>
        <signingProvider type="Sitecore.Services.Infrastructure.Sitecore.Security.SymetricKeySigningProvider, Sitecore.Services.Infrastructure.Sitecore">
          <param desc="connectionStringName">Sitecore.Services.Token.SecurityKey</param>
        </signingProvider>
      </tokenSecurity>
    </api>
  </sitecore>
</configuration>
```
### or Asymmetric key signing provider
```xml
<configuration xmlns:patch="http://www.sitecore.net/xmlconfig/">
  <sitecore>
    <settings>
      <setting name="Sitecore.Services.Token.Authorization.Enabled">
        <patch:attribute name="value">true</patch:attribute>
      </setting>
    </settings>
    <api>
      <tokenSecurity>
        <signingProvider type="Sitecore.Services.Infrastructure.Sitecore.Security.X509SigningProvider, Sitecore.Services.Infrastructure.Sitecore">
          <param desc="thumbprint">‎‎fe14593dd66b2406c5269d742d04b6e1ab03adb1</param>
          <param desc="storeName">TrustedPublisher</param>
          <param desc="storeLocation">LocalMachine</param>
        </signingProvider>
      </tokenSecurity>
    </api>
  </sitecore>
</configuration>
```
## Step 2 - Add encryption key into your connection strings if you are using symmetric key signing provider. Please **DO NOT** use the Sitecore default value below.
```xml
<connectionStrings>
  <add name="Sitecore.Services.Token.SecurityKey" connectionString="key=GHUwnYMxb75Td25yqyVdQQ8QQ8RzBG6T" />
</connectionStrings>
```
## Step 3 - Consuming Web API
### Obtains a JWT authorisation token
```javascript
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "https://sitecorex.local/sitecore/api/ssc/auth/login",
  "method": "POST",
  "headers": {
    "content-type": "application/x-www-form-urlencoded",
    "cache-control": "no-cache"
  },
  "data": {
    "username": "admin",
    "password": "b",
    "domain": "sitecore"
  }
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```
Sitecore retuns a token like
```json
{
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJVc2VyIjoic2l0ZWNvcmVcXGFkbWluIiwiaXNzIjoiU2l0ZWNvcmUiLCJleHAiOjE1MDE4NDYyNDgsIm5iZiI6MTUwMTg0NTA0OH0.Fo9GqGV_WVORSTQa7Rha0qPUkY6Ve7FNgCEl6wLGpIg"
}
```
### Calls Web API with the token
```javascript
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://sitecorex.local/api/v1/test",
  "method": "GET",
  "headers": {
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJVc2VyIjoic2l0ZWNvcmVcXGFkbWluIiwiaXNzIjoiU2l0ZWNvcmUiLCJleHAiOjE1MDE4NDYyNDgsIm5iZiI6MTUwMTg0NTA0OH0.Fo9GqGV_WVORSTQa7Rha0qPUkY6Ve7FNgCEl6wLGpIg",
    "cache-control": "no-cache"
  }
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```
***
#### References
1. [JWT.io](https://jwt.io/)