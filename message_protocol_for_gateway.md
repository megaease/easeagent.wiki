# /v1/zipkin_spans

## Common fields

* traceId
* id
* name
* parentId
* ~~timestamp~~ - optional
* ~~duration~~ - optional
* annotations - allow empty
  * timestamp
  * value
  * endpoint
    * serviceName
    * ipv4
* binaryAnnotations - allow empty
  * key
  * value
  * endpoint
    * serviceName
    * ipv4


> The minimum schema is `[]`, which is heath-check content, and it should be ingored.

## Example

```
[
  {
    "traceId": "8bdb50e525051192",
    "id": "80cd69ab70f8b841",
    "name": "http_recv",
    "parentId": "8bdb50e525051192",
    "timestamp": 1489995012857677,
    "duration": 1041094,
    "annotations": [
      {
        "timestamp": 1489995012858181,
        "value": "sr",
        "endpoint": {
          "serviceName": "okr-backend-gateway",
          "ipv4": "172.18.0.7"
        }
      }
    ],
    "binaryAnnotations": [
      {
        "key": "component",
        "value": "servlet",
        "endpoint": {
          "serviceName": "okr-backend-gateway",
          "ipv4": "172.18.0.7"
        }
      },
      {
        "key": "system",
        "value": "OKR",
        "endpoint": {
          "serviceName": "okr-backend-gateway",
          "ipv4": "172.18.0.7"
        }
      }

    ]
  }
]
```

# /v1/app_metrics

## common fields

```json
{
  "@timestamp": 1483618250000,
  "type": "get_jdbc_connection",
  "name": "get_jdbc_connection",
  "application": "backend",
  "system": "2ff4ba28-08f3-4111-b6df-dc6c61284d18",
  "hostname": "OKR",
  "hostipv4": "172.31.5.25",
  "instance": "web1",
  "measurement_start": "1483353731594",
  "count": 22558,
  "m1_rate": 0.07982313850234074,
  "m5_rate": 0.08429964436701744,
  "m15_rate": 0.08493885570690576,
  "mean_rate": 0.08527692632241543,
  "m1_count": 5,
  "m5_count": 26,
  "m15_count": 77
}
```
## Examples

### jdbc_statment
```json
{
  "@timestamp": 1483618250000,
  "type": "jdbc_statement",
  "name": "jdbc_statement",
  "signature": "NotifyTaskExecutorServiceImpl#sendNotifyMail",
  "application": "backend",
  "system": "okr",
  "hostname": "OKR",
  "hostipv4": "172.31.5.25",
  "instance": "web1",
  "measurement_start": "1483353731594",
  "count": 2646,
  "m1_rate": 0.015353865008980947,
  "m5_rate": 0.011092893187548282,
  "m15_rate": 0.010362392430256589,
  "mean_rate": 0.010002981135062991,
  "m1_count": 1,
  "m5_count": 3,
  "m15_count": 9,
  "min": 0,
  "max": 1,
  "mean": 0.7772997527845117,
  "median": 1,
  "std": 0.4160587063211737,
  "p25": 1,
  "p75": 1,
  "p95": 1,
  "p98": 1,
  "p99": 1,
  "p999": 1
}
```

### get_jdbc_connection

```json
{
  "@timestamp": 1483618250000,
  "type": "get_jdbc_connection",
  "name": "get_jdbc_connection",
  "url": "jdbc:mysql:||localhost|easeteam-root@localhost",
  "application": "backend",
  "system": "okr",
  "hostname": "OKR",
  "hostipv4": "172.31.5.25",
  "instance": "web1",
  "measurement_start": "1483353731594",
  "count": 22558,
  "m1_rate": 0.07982313850234074,
  "m5_rate": 0.08429964436701744,
  "m15_rate": 0.08493885570690576,
  "mean_rate": 0.08527692632241543,
  "m1_count": 5,
  "m5_count": 26,
  "m15_count": 77,
  "min": 0.019975,
  "max": 0.516932,
  "mean": 0.04709865255859028,
  "median": 0.041128,
  "std": 0.035359128694331554,
  "p25": 0.032736,
  "p75": 0.059182,
  "p95": 0.063017,
  "p98": 0.063017,
  "p99": 0.063017,
  "p999": 0.43349
}
```
### request_throughput

```json
{
  "@timestamp": 1483618250000,
  "type": "request_throughput",
  "name": "request_throughput",
  "request_name": "Query User Org Root Object By User",
  "http_code": "200",
  "url": "/okr/usrs/9/org-root-objs/",
  "application": "backend",
  "system": "okr",
  "hostname": "OKR",
  "hostipv4": "172.31.5.25",
  "instance": "web1",
  "measurement_start": "1483353731594",
  "count": 2,
  "m1_rate": 6.541718009507722e-222,
  "m5_rate": 1.3331627386702238e-45,
  "m15_rate": 3.751200673917625e-16,
  "mean_rate": 6.550932001144668e-05,
  "m1_count": 0,
  "m5_count": 0,
  "m15_count": 0
}
```
### request_error_throughput

```json
{
  "@timestamp": 1483618250000,
  "type": "request_error_throughput",
  "name": "request_error_throughput",
  "request_name": "PUT /notification/notifications",
  "url": "/okr/notification/notifications",
  "application": "backend",
  "system": "okr",
  "hostname": "OKR",
  "hostipv4": "172.31.5.25",
  "instance": "web1",
  "measurement_start": "1483353731594",
  "count": 5784,
  "m1_rate": 0.030249981977429605,
  "m5_rate": 0.02345536148202596,
  "m15_rate": 0.02239998091997233,
  "mean_rate": 0.021866341441705787,
  "m1_count": 2,
  "m5_count": 7,
  "m15_count": 20
}
```

# /v1/app_requests

## common fields

```json
{
  "@timestamp": "2017-01-05T12:08:32.353+0000",
  "type": "http_request",
  "name": "Query User Org Root Object By User",
  "system": "okr",
  "application": "backend",
  "hostname": "OKR",
  "hostipv4": "172.31.5.25",
  "instance": "web1",
  "measurement_start": 1483353731594,
  "id": "4e7185db-b17d-49a8-ad44-e6dc1851a39a",
  "callStackJson":"{}"
}
```

## Examples

### http_request

```json
{
  "id": "4e7185db-b17d-49a8-ad44-e6dc1851a39a",
  "type": "http_request",
  "name": "Query User Org Root Object By User",
  "executionTime": 6,
  "executionTimeDb": 0,
  "executionCountDb": 0,
  "executionTimeCpu": 2,
  "error": false,
  "parameters": {
    "start": "0",
    "locale": "zh",
    "tok": "eyJhbGciOiJIUzI1NiJ9.eyJ1aWQiOjEsImV4cCI6MTQ4MTE2NjI5MSwic3ViIjoiT0tSIiwiaXNzIjoiaHR0cHM6XC9cL3d3dy5oZXh0ZWMuY29tIn0.wQ6GSGinfCsxlKDzDPBS87bkz6PkaCfL70nfweHbl1I",
    "size": "20"
  },
  "system": "okr",
  "application": "backend",
  "hostname": "OKR",
  "instance": "easeteam.com",
  "uniqueVisitorId": "277a14967abb61a0696235c562724d5477d87a49",
  "url": "/okr/usrs/1/org-root-objs/",
  "statusCode": 200,
  "headers": {
    "content-type": "application/json;charset=UTF-8",
    "connection": "close",
    "accept-language": "zh-CN,zh;q=0.8,und;q=0.6,en;q=0.4",
    "host": "easeteam.com",
    "x-forwarded-for": "54.222.136.50",
    "accept": "application/json, text/javascript, */*; q=0.01",
    "x-real-ip": "54.222.136.50",
    "user-agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/55.0.2883.75 Safari/537.36",
    "x-requested-with": "XMLHttpRequest",
    "referer": "http://easeteam.com/home",
    "accept-encoding": "gzip, deflate, sdch"
  },
  "method": "GET",
  "bytesWritten": 44,
  "userAgent": {
    "type": "Browser",
    "device": "Personal computer",
    "os": "OS X",
    "osFamily": "OS X",
    "osVersion": "10.12.1",
    "browser": "Chrome",
    "browserVersion": "55.0.2883.75"
  },
  "callStackJson": "{\"signature\":\"Query User Org Root Object By User\",\"signatureRaw\":null,\"executionTime\":6728862,\"children\":[{\"signature\":\"UserOrganizationsRootObjectRespDto com.hexadecimal.okr.api.resource.UserResource.queryUserOrgRootObjectByUser(Long,String,Integer,Integer,String)\",\"signatureRaw\":null,\"executionTime\":5268557,\"children\":[{\"signature\":\"void com.hexadecimal.okr.auth.aspect.AuthenticateAspect.checkTokenPrivilege(JoinPoint)\",\"signatureRaw\":null,\"executionTime\":4352602,\"children\":[{\"signature\":\"void com.hexadecimal.okr.auth.aspect.AuthenticateAspect.beginAuthenticate(String,BaseRequestDto,AuthParamContext)\",\"signatureRaw\":null,\"executionTime\":4348590,\"children\":[{\"signature\":\"void com.hexadecimal.okr.auth.service.BaseAuthenticatePolicy.authenticate(Long,String,BaseRequestDto,AuthParamContext)\",\"signatureRaw\":null,\"executionTime\":4345966,\"children\":[{\"signature\":\"Long com.hexadecimal.okr.auth.service.AuthenticateServiceImpl.authenticateUser(String)\",\"signatureRaw\":null,\"executionTime\":4339489,\"children\":[{\"signature\":\"AuthProcessResult com.hexadecimal.okr.auth.service.AuthenticateServiceImpl.parseJwtString(String)\",\"signatureRaw\":null,\"executionTime\":3879422,\"children\":[],\"shortSignature\":\"AuthenticateServiceImpl#parseJwtString\",\"ioquery\":false,\"netExecutionTime\":3879422}],\"shortSignature\":\"AuthenticateServiceImpl#authenticateUser\",\"ioquery\":false,\"netExecutionTime\":460067}],\"shortSignature\":\"BaseAuthenticatePolicy#authenticate\",\"ioquery\":false,\"netExecutionTime\":6477}],\"shortSignature\":\"AuthenticateAspect#beginAuthenticate\",\"ioquery\":false,\"netExecutionTime\":2624}],\"shortSignature\":\"AuthenticateAspect#checkTokenPrivilege\",\"ioquery\":false,\"netExecutionTime\":4012},{\"signature\":\"OKRWebApiException com.hexadecimal.okr.api.exception.OKRWebApiExceptionFactory.createOKRWebApiException(Exception,LocaleEnums)\",\"signatureRaw\":null,\"executionTime\":833646,\"children\":[],\"shortSignature\":\"OKRWebApiExceptionFactory#createOKRWebApiException\",\"ioquery\":false,\"netExecutionTime\":833646}],\"shortSignature\":\"UserResource#queryUserOrgRootObjectByUser\",\"ioquery\":false,\"netExecutionTime\":82309}],\"shortSignature\":null,\"ioquery\":false,\"netExecutionTime\":1460305}",
  "status": "OK",
  "@timestamp": "2017-01-05T12:08:32.353+0000",
  "measurement_start": 1483353731594,
  "hostipv4": "172.31.5.25",
  "callStack": "----------------------------------------------------------------------\nSelftime (ms)              Total (ms)                 Method signature\n----------------------------------------------------------------------\n000001.46  022% ██░░░░░░░░ 000006.73  100% ██████████ Query User Org Root Object By User\n000000.08  001% ░░░░░░░░░░ 000005.27  078% ███████▓░░ └── UserOrganizationsRootObjectRespDto com.hexadecimal.okr.api.resource.UserResource.queryUserOrgRootObjectByUser(Long,String,Integer,Integer,String)\n000000.00  000% ░░░░░░░░░░ 000004.35  065% ██████░░░░     ├── void com.hexadecimal.okr.auth.aspect.AuthenticateAspect.checkTokenPrivilege(JoinPoint)\n000000.00  000% ░░░░░░░░░░ 000004.35  065% ██████░░░░     │   └── void com.hexadecimal.okr.auth.aspect.AuthenticateAspect.beginAuthenticate(String,BaseRequestDto,AuthParamContext)\n000000.01  000% ░░░░░░░░░░ 000004.35  065% ██████░░░░     │       └── void com.hexadecimal.okr.auth.service.BaseAuthenticatePolicy.authenticate(Long,String,BaseRequestDto,AuthParamContext)\n000000.46  007% ▓░░░░░░░░░ 000004.34  064% ██████░░░░     │           └── Long com.hexadecimal.okr.auth.service.AuthenticateServiceImpl.authenticateUser(String)\n000003.88  058% █████▓░░░░ 000003.88  058% █████▓░░░░     │               └── AuthProcessResult com.hexadecimal.okr.auth.service.AuthenticateServiceImpl.parseJwtString(String)\n000000.83  012% █░░░░░░░░░ 000000.83  012% █░░░░░░░░░     └── OKRWebApiException com.hexadecimal.okr.api.exception.OKRWebApiExceptionFactory.createOKRWebApiException(Exception,LocaleEnums)\n",
  "containsCallTree": true
}

```

