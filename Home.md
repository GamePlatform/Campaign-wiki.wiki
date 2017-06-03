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
| /api/campaign/locations/{locaitonID(String)}?aid={appID(String)}&did={deviceID(String)}&ec={campaginID_1(String)}&ec={campaginID_2(String)}&ec={campaginID_3(String)} | GET |  | {'aid':{aid(String)},'did':{did(String)},'images':[{'url':'http://wallpaper-gallery.net/images/image/image-13.jpg'},{'url':'https://www.w3schools.com/css/img_fjords.jpg'}]} |

# SDK
void loadCampaign( int LocationID )