# Campaign Platform
게임내 광고(팝업)을 쉽게 쉽게 띄울수 있도록 webview와 이미지 등록 운영툴을 제공하는 서비스

# API Spec
| Version | 0.0.1 |
| - | - |

| Request URL | Method | Request JSON | Response JSON |
| - | - | - | - |
| /api/campaign/locaitons/{locaitonID(String)} | GET |  | { “images” : [{ “url”:“http://abdc.com/a12398“},{ “url”:“http://abdc.com/a12312323"}]} |

| Version | 0.0.2 |
| - | - |

| Request URL | Method | Request parameter | Response JSON |
| - | - | - | - |
| /api/campaign/locations/{locaitonID(String)}?aid={appID(String)}&did={deviceID(String)}&ec={campaginID_1(String)}&ec={campaginID_2(String)}&ec={campaginID_3(String)} | GET |  | ```status:200, { "count": 2 , "campaigns" : [ { "campaign_order": 1, "campaign_id" : "abcadf", "url" : "http://abdc.com/a12398", "ad_expire_day": 7 },{ "order": 2, "campaign_id" : "zxcv", "url" : "http://abdc.com/a12398", "ad_expire_day": 1 } ]}``` |

| Request URL | Method | Request JSON | Response JSON |
| - | - | - | - |
| /api/apps | GET |  | ```status:200, { "count" : 2 , "apps" : [ { "id" : 1, "title" : "test1" }, { "id" : 2, "title" : "test2" } ] }``` |
| /api/apps | POST | ```status:200, { "app_info" : [ { "id" : 6, "title" : "test6" } ] }``` | ```{'result':'Your app has been successfully registered.'}``` |
| /api/apps/:aid | PUT |  | ```status:200, {'result':'Your app has been successfully updated.'}``` |
| /api/apps/:aid | DELETE |  | ```status:200, {'result':'Your app has been successfully deleted.'}``` |
| /api/apps/:aid | GET |  | ```status:200, { "title" : "test1" }``` |

# SDK
void loadCampaign( int LocationID )