# Campaign Platform

# API Spec
| Request URL | Method | Parameter:type | Response JSON |
| - | - | - | - |
| /api/campaign/read/locationID | get | locationID: "int" | { “isExist”: “true” or “false”, “images” : [{ “url”:“http://abdc.com/a12398“},{ “url”:“http://abdc.com/a12312323 (http://abdc.com/a12398)“}]} |

# SDK
array loadCampaign( int LocationID )