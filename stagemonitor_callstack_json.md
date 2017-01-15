```json
{
  "signature": "Query User Org Root Object By User",
  "signatureRaw": null,
  "executionTime": 6728862,
  "children": [
    {
      "signature": "UserOrganizationsRootObjectRespDto com.hexadecimal.okr.api.resource.UserResource.queryUserOrgRootObjectByUser(Long,String,Integer,Integer,String)",
      "signatureRaw": null,
      "executionTime": 5268557,
      "children": [
        {
          "signature": "void com.hexadecimal.okr.auth.aspect.AuthenticateAspect.checkTokenPrivilege(JoinPoint)",
          "signatureRaw": null,
          "executionTime": 4352602,
          "children": [
            {
              "signature": "void com.hexadecimal.okr.auth.aspect.AuthenticateAspect.beginAuthenticate(String,BaseRequestDto,AuthParamContext)",
              "signatureRaw": null,
              "executionTime": 4348590,
              "children": [
                {
                  "signature": "void com.hexadecimal.okr.auth.service.BaseAuthenticatePolicy.authenticate(Long,String,BaseRequestDto,AuthParamContext)",
                  "signatureRaw": null,
                  "executionTime": 4345966,
                  "children": [
                    {
                      "signature": "Long com.hexadecimal.okr.auth.service.AuthenticateServiceImpl.authenticateUser(String)",
                      "signatureRaw": null,
                      "executionTime": 4339489,
                      "children": [
                        {
                          "signature": "AuthProcessResult com.hexadecimal.okr.auth.service.AuthenticateServiceImpl.parseJwtString(String)",
                          "signatureRaw": null,
                          "executionTime": 3879422,
                          "children": [],
                          "shortSignature": "AuthenticateServiceImpl#parseJwtString",
                          "ioquery": false,
                          "netExecutionTime": 3879422
                        }
                      ],
                      "shortSignature": "AuthenticateServiceImpl#authenticateUser",
                      "ioquery": false,
                      "netExecutionTime": 460067
                    }
                  ],
                  "shortSignature": "BaseAuthenticatePolicy#authenticate",
                  "ioquery": false,
                  "netExecutionTime": 6477
                }
              ],
              "shortSignature": "AuthenticateAspect#beginAuthenticate",
              "ioquery": false,
              "netExecutionTime": 2624
            }
          ],
          "shortSignature": "AuthenticateAspect#checkTokenPrivilege",
          "ioquery": false,
          "netExecutionTime": 4012
        },
        {
          "signature": "OKRWebApiException com.hexadecimal.okr.api.exception.OKRWebApiExceptionFactory.createOKRWebApiException(Exception,LocaleEnums)",
          "signatureRaw": null,
          "executionTime": 833646,
          "children": [],
          "shortSignature": "OKRWebApiExceptionFactory#createOKRWebApiException",
          "ioquery": false,
          "netExecutionTime": 833646
        }
      ],
      "shortSignature": "UserResource#queryUserOrgRootObjectByUser",
      "ioquery": false,
      "netExecutionTime": 82309
    }
  ],
  "shortSignature": null,
  "ioquery": false,
  "netExecutionTime": 1460305
}
```