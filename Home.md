**OnWP: native Android app for WordPress**

**Document guide for using OnWP template**

_**1. Update Android Studio**_
- Update the latest version
- If you get message about VCS like this: Invalid VCS root mapping --> Close this notification
 
_**2. Edit URL**_
- Go to the app > com.datafy.ontin > Config.java
- Edit this line _public static String SITE_URL = "https://ontin.vn";_ --> replace with your URL

_**3. Hide category**_
- Edit this line: _var listCategoryNotShow = ["featured","uncategorized","politics","test1","test2","test3","test4","test5","test6"]_
- Choose category you want to hide

_**4. Config Admob**_
- Go to the folder res > values > strings.xml
- Edit this line: _<string name="admob">ca-app-pub-2974739507750700~9441357084</string>_ --> replace your Admob ID

_**5. Config Admob Banner and Native Ads**_
- Go to the folder res > values > strings.xml
- Banner Ads: edit this line: _<string name="banner_ad_unit_id">ca-app-pub-2974739507750700/3394823482</string>_ --> replace your banner ad unit id 
- Native Ads: edit this line: _<string name="admob_native_unit_id">ca-app-pub-2974739507750700/4374725053</string>_ --> replace your Native ad unit id 

- Go to the app > com.datafy.ontin > Config.java
- Show native ads after x posts --> edit this line: _public static final int NATIVE_ADS_FREQUENCY = 10;_


<string name="about_page_url">https://datafy.vn/</string>
<string name="nav_header_title">Ontin</string>
<string name="nav_header_subtitle">contact@datafy.vn</string>
<string name="about_page_url">https://datafy.vn/</string>
<string name="app_name">Ontin</string>
<string name="site_slogan">Thế giới thông tin</string>

_**6. Change Navigation Title**_

_**7. Enable REST API on your WordPress**_

- If get 404 when browse to http://yoursitename.com/wp-json/wp/v2/posts
- Go to admin, settings, permalinks, choose "Post Name"
- Click "Save Changes"
- Browse to http://yoursitename.com/wp-json/wp/v2/posts

--> success. page displays JSON response

For more info, please check here: https://stackoverflow.com/questions/34670533/wordpress-rest-api-wp-api-404-error

_**8. Setup User for mobile app only**_

**Prepare**
- If you want to protect your site from anonymous, you should disable the WP REST API for visitors not logged into WordPress. Install this plugin for your WordPress: Disable WP REST API
- To allow mobile app using Rest API, install this plugin for you WordPress: Application Passwords

--> Go to WordPress Admin Area: Menu > Users > All Users

--> Choose Edit from 1 admin user, scroll at bottom of the page, you will se an area named "Application Passwords"

--> Input "New Application Password Name": ex: android

--> Click "Add New", save the generated password. It's similar to "r0NW vqP1 H1Ci tB7P 4Z0r vD5U". Be sure to save this in a safe location. You will not be able to retrieve it.

**Config**
- Go to the app > com.datafy.ontin.network > ApiClient.java
- Edit this line _String credential = Credentials.basic("user", "generated_pw");_
--> Replace "user" by your WordPress user's name
--> Replace "generated_pw" by your generated password

_**9. Prevent anonymous access**_
- Install plugin "Disable WP REST API" on WordPress. 

--------
**Everything is OK now. You are ready to earn money!!**
--------
_**10. Config OneSignal**_
- Follow this guide: https://www.youtube.com/watch?v=lGCAmFcp92w

_**10. Send Notifications**_
- Login to One Signal
- Choose your app > Open menu "Messages"
- Choose "NEW PUSH"
- Input Title, Message
- Input LAUNCH URL: xxx://398629   --> Replace "398629" by your Post Id (WordPress). Follow this link to know how to get Post Id: https://kinsta.com/knowledgebase/wordpress-get-post-id/
