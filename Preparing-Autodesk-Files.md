This page outlines the steps required to create a web-hosted Autodesk model:

## Register an app

Visit [the Autodesk API home page](https://developer.autodesk.com) and register an app. Store your Client ID and Client Secret.

## Acquire a "two-legged" access token with [all] scopes

[Documentation](https://developer.autodesk.com/en/docs/oauth/v2/reference/http/authenticate-POST/) | 
[Overview of scopes](https://developer.autodesk.com/en/docs/oauth/v2/overview/scopes/)

Sample request:

```
curl -v 'https://developer.api.autodesk.com/authentication/v1/authenticate' -X 'POST' -H 'Content-Type: application/x-www-form-urlencoded' -d 'client_id=YOUR-CLIENT-ID&client_secret=YOUR-CLIENT-SECRET&grant_type=client_credentials&scope=user-profile:read%20data:read%20data:write%20data:create%20data:search%20bucket:create%20bucket:read%20bucket:update%20bucket:update%20bucket:delete%20code:all%20account:read%20account:write'
```

Response:

```
  {
    "access_token": "Tohq0VhDcn0Yip6d9h72o0Fawq7G",
    "token_type": "Bearer",
    "expires_in": 86399
  }
```

## Create a bucket and bucket policy

The authorization field must be the access_token sent in the Oauth registration response above:

```
curl -v "https://developer.api.autodesk.com/oss/v2/buckets" -X POST -H "Content-Type: application/json" -H "Authorization: Bearer YOUR-OAUTH-TOKEN" -d '{"bucketKey":"YOUR-BUCKET-KEY","policyKey":"persistent"}'
```

Response:
```
  {
    "bucketKey": "YOUR-BUCKET-KEY",
    "bucketOwner": "YOUR-BUCKET-OWNER",
    "createdDate": 1473434005224,
    "permissions": [
      {
        "authId": "YOUR-AUTH-ID",
        "access": "full"
      }
    ],
    "policyKey": "persistent"
  }
```

## Verify that the bucket exists

Note that the param after buckets is the bucketKey identified above, and the bearer is the access token identified above:

```
curl -v 'https://developer.api.autodesk.com/oss/v2/buckets/YOUR-BUCKET-KEY/details' -X 'GET' -H 'Authorization: Bearer YOUR-OAUTH-TOKEN'
```

Response:

```
  {
    "bucketKey": "YOUR-BUCKET-KEY",
    "bucketOwner": "YOUR-BUCKET-OWNER",
    "createdDate": 1473434005224,
    "permissions": [
      {
        "authId": "YOUR-OAUTH-TOKEN",
        "access": "full"
      }
    ],
    "policyKey": "persistent"
  }
```

## Add an [nwd file] object to the bucket

[Documentation](https://developer.autodesk.com/en/docs/data/v2/reference/http/buckets-:bucketKey-objects-:objectName-PUT/)

```
curl -v 'https://developer.api.autodesk.com/oss/v2/buckets/gathering-a-bulding-bucket/objects/YOUR-FILE.nwd' -X 'PUT' -H 'Authorization: Bearer Tohq0VhDcn0Yip6d9h72o0Fawq7G' -H 'Content-Type: application/octet-stream' -T 'YOUR-FILE.nwd'
```

Response:

```
  {
    "bucketKey" : "gathering-a-bulding-bucket",
    "objectId" : "urn:adsk.objects:os.object:gathering-a-bulding-bucket/Yale_Residential_Colleges_Arch.nwd",
    "objectKey" : "Yale_Residential_Colleges_Arch.nwd",
    "sha1" : "c0e5981805a2ff6919efb4e08067b20646346885",
    "size" : 174770718,
    "contentType" : "application/octet-stream",
    "location" : "https://developer.api.autodesk.com/oss/v2/buckets/gathering-a-bulding-bucket/objects/Yale_Residential_Colleges_Arch.nwd"
  }
```

## Transform the objectID to a base64 encoding

NB: The Autodesk documentation refers to the objectID as as source URN as well:
[Online conversion tool](http://www.freeformatter.com/base64-encoder.html)

Result:

```
dXJuOmFkc2sub2JqZWN0czpvcy5vYmplY3Q6Z2F0aGVyaW5nLWEtYnVsZGluZy1idWNrZXQvWWFsZV9SZXNpZGVudGlhbF9Db2xsZWdlc19BcmNoLm53ZA==
```

## Remove trailing padding to make base64 encoding url safe

Result:

```
dXJuOmFkc2sub2JqZWN0czpvcy5vYmplY3Q6Z2F0aGVyaW5nLWEtYnVsZGluZy1idWNrZXQvWWFsZV9SZXNpZGVudGlhbF9Db2xsZWdlc19BcmNoLm53ZA
```

## Translate the source file into an SVF format with 2d + 3d views

```
curl -X 'POST' -H 'Authorization: Bearer YOUR-AUTH-TOKEN' -H 'Content-Type: application/json' -v 'https://developer.api.autodesk.com/modelderivative/v2/designdata/job' -d '{"input": {"urn": "YOUR-OBJECT-URN"},"output": {"formats": [{"type": "svf","views": ["2d","3d"]}]}}'
```

Response:

```
  {
    "result": "success",
    "urn": "YOUR-URN",
    "acceptedJobs": {
      "output": {
        "formats": [
          {
            "type": "svf",
            "views": [
              "2d",
              "3d"
            ]
          }
        ]
      }
    }
  }
```

## Verify the job is done

The param after designdata is the urn identified above

```curl -X 'GET' -H 'Authorization: Bearer YOUR-AUTH-TOKEN' -v 'https://developer.api.autodesk.com/modelderivative/v2/designdata/YOUR-OBJECT-URN/manifest'```

Response:
```
  {
    "type": "manifest",
    "hasThumbnail": "true",
    "status": "success",
    "progress": "complete",
    "region": "US",
    "urn": "YOUR-OBJECT-URN",
    "version": "1.0",
    "derivatives": [
      {
        "name": "YOUR FILENAME",
        "hasThumbnail": "true",
        "status": "success",
        "progress": "complete",
        "outputType": "svf",
        "children": [
          {
            "guid": "STRING",
            "name": "3D View: X-N-3D_Navis",
            "hasThumbnail": "true",
            "role": "3d",
            "viewableID": "STRING",
            "useAsDefault": true,
            "status": "success",
            "type": "geometry",
            "progress": "complete",
            "children": [
              {
                "guid": "STRING",
                "name": "Default",
                "role": "3d",
                "camera": [
                  -365.275635,
                  237.526062,
                  373.126038,
                  -260.075684,
                  392.281525,
                  112.62886,
                  0.456592,
                  0.671675,
                  0.583418,
                  1.83008,
                  45,
                  762.533325,
                  1
                ],
                "useAsDefault": true,
                "status": "success",
                "type": "view",
                "hasThumbnail": "true",
                "children": [
                  {
                    "guid": "STRING",
                    "type": "resource",
                    "urn": "STRING",
                    "role": "thumbnail",
                    "mime": "image/png",
                    "resolution": [
                      400,
                      400
                    ]
                  },
                  {
                    "guid": "STRING",
                    "type": "resource",
                    "urn": "STRING",
                    "role": "thumbnail",
                    "mime": "image/png",
                    "resolution": [
                      200,
                      200
                    ]
                  },
                  {
                    "guid": "STRING",
                    "type": "resource",
                    "urn": "STRING",
                    "role": "thumbnail",
                    "mime": "image/png",
                    "resolution": [
                      100,
                      100
                    ]
                  }
                ]
              },
              {
                "guid": "STRING",
                "type": "resource",
                "urn": "STRING",
                "role": "graphics",
                "mime": "application/autodesk-svf"
              }
            ]
          }
        ]
      }
    ]
  }
```

That's it! You're now prepared to [work with the model in the browser](https://developer.autodesk.com/en/docs/viewer/v2/tutorials/basic-viewer/).