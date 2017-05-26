# Campaign Platform
게임내 광고(팝업)을 쉽게 쉽게 띄울수 있도록 webview와 이미지 등록 운영툴을 제공하는 서비스

# API Spec
| Request URL | Method | Request JSON | Response JSON |
| - | - | - | - |
| /api/campaign/locaitons/{locaitonID(String)} | GET |  | { “images” : [{ “url”:“http://abdc.com/a12398“},{ “url”:“http://abdc.com/a12312323"}]} |

# SDK
void loadCampaign( int LocationID )