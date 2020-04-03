**OnWP: native Android app for WordPress - https://patcell.com/**

**Document guide for using OnWP template**

_**1. Update Android Studio**_
- Update the latest version
- If you get message about VCS when opening the app like this: Invalid VCS root mapping --> Close this notification
 
_**2. Edit URL**_
- Go to the app > com.datafy.onwp > Config.java
- Edit this line _public static String SITE_URL = "https://datafy.xyz/";_ --> replace with your URL

_**3. Hide category**_
- Go to the app > com.datafy.onwp > Config.java
- Edit this line: _public static List<String> stringsCategoryNoShow = Arrays.asList("uncategorized", "sup 2", "sup3");_
- Choose category you want to hide (case sensitive)

_**4. Config Admob**_
- Go to the folder res > values > strings.xml
- Edit this item: _string name="admob"_ --> replace your Admob ID (Application ID)

_**5. Config Admob Banner and Native Ads**_
- Go to the folder res > values > strings.xml
- Banner Ads: edit this item: _string name="banner_ad_unit_id"_ --> replace with your banner ad unit id 
- Native Ads: edit this item: _string name="admob_native_unit_id"_ --> replace with your Native ad unit id 

- Go to the app > com.datafy.onwp > Config.java
- Show native ads after x posts --> edit this line: _public static final int NATIVE_ADS_FREQUENCY = 10;_

_**6. Change Navigation Title**_
- Go to the folder res > values > strings.xml
- Edit this item: _string name="nav_header_title"_

_**7. App Information**_
- Go to the folder res > values > strings.xml
- Edit this item: _string name="app_name"_ to change App name
- Edit this item: _string name="site_slogan"_ to change Slogan
- Edit this item: _string name="about_page_url"_ to change About Page URL

_**8. Default Image**_
- Go to the app > com.datafy.onwp > Config.java
- Edit this line _public static final String DEFAULT_IMAGE_URL = "https://ontin.vn/wp-content/uploads/2019/06/cropped-ColorMag_header.png";_ --> replace with your image URL

_**9. Enable REST API on your WordPress**_

- If get 404 when browse to http://yoursitename.com/wp-json/wp/v2/posts
- Go to admin, settings, permalinks, choose "Post Name"
- Click "Save Changes"
- Browse to http://yoursitename.com/wp-json/wp/v2/posts

--> success. page displays JSON response

For more info, please check here: https://stackoverflow.com/questions/34670533/wordpress-rest-api-wp-api-404-error

_**10. Setup User for mobile app only**_

**Prepare**
- If you want to protect your site from anonymous, you should disable the WP REST API for visitors not logged into WordPress. Install this plugin for your WordPress: Disable WP REST API
- To allow mobile app using Rest API, install this plugin for you WordPress: Application Passwords

--> Go to WordPress Admin Area: Menu > Users > All Users

--> Choose Edit from 1 admin user, scroll at bottom of the page, you will se an area named "Application Passwords"

--> Input "New Application Password Name": ex: android

--> Click "Add New", save the generated password. It's similar to "r0NW vqP1 H1Ci tB7P 4Z0r vD5U". Be sure to save this in a safe location. You will not be able to retrieve it.

**Config**
- Go to the app > com.datafy.onwp.network > ApiClient.java
- Edit this line _String credential = Credentials.basic("user", "generated_pw");_
--> Replace "user" by your WordPress user's name
--> Replace "generated_pw" by your generated password

_**11. Prevent anonymous access**_
- Install plugin "Disable WP REST API" on WordPress. 

--------
**Everything is OK now. You are ready to earn money!!**
--------
_**12. Config OneSignal**_
- Follow this guide: https://www.youtube.com/watch?v=lGCAmFcp92w

_**13. Send Notifications**_
- Login to One Signal
- Choose your app > Open menu "Messages"
- Choose "NEW PUSH"
- Input Title, Message
- Input LAUNCH URL: xxx://398629   --> Replace "398629" by your Post Id (WordPress). Follow this link to know how to get Post Id: https://kinsta.com/knowledgebase/wordpress-get-post-id/

_**14. Add images to Icon folder**_
- Use Android Studio to open project
- Drag images file from Finder (Mac) or Explorer (Win) to folder res/drawable

_**15. Choose icons image for menu items**_
- Go to the app > com.datafy.onwp > Config.java
- Edit this line: _public static List<ModelImage> listIcon = Arrays.asList(new ModelImage(R.drawable.wallet,"Youtube"), new ModelImage(R.drawable.bg_share,"Music"), new ModelImage(R.drawable.ic_info,"Mobile"));_

Where is
- R.drawable.imageName: name of image in drawable folder
- "Sports", "Music", "Mobile": category name

If you want to use default icon for menu items
- Go to the app > com.datafy.onwp > Config.java
- Comment out line 158: _public static List<ModelImage> listIcon = Arrays.asList(new ModelImage(R.drawable.wallet,"Youtube"), new ModelImage(R.drawable.bg_share,"Music"), new ModelImage(R.drawable.ic_info,"Mobile"));_
- Remove comment at line 155: _public static List<ModelImage> listIcon = new ArrayList<>();_

_**16. Add URL to Left Menu**_
- Go to the app > com.datafy.onwp > Config.java
- Edit this line: _public static List<Category> listMenuAdd = Arrays.asList(new Category("Google","http://www.google.com",1), new Category("Youtube","https://www.youtube.com",4));_

Where is
- "Google", "Youtube": menu name
- "http://www.google.com", "https://www.youtube.com": url
- 1, 3: menu position on Left Menu

If you don't want to add any url to menu
- Go to the app > com.datafy.onwp > Config.java
- Comment out line 37: _public static List<Category> listMenuAdd = Arrays.asList(new Category("Google","http://www.google.com",1), new Category("Youtube","https://www.youtube.com",4));_
- Remove comment at line 148: _public static List<Category> listMenuAdd = new ArrayList<>();_

_**17. Change Application Logo**_
- Create a logo: png file with size: 1024x1024
- Go to this link: https://appicon.co/
- Drag logo file and choose option Android
- Click to generate and get a zip file AppIcons.zip
- Extract zip file, access to folder android: 
![](https://github.com/Patcell/onwp_android/blob/master/Screen%20Shot%202020-02-13%20at%2011.51.51.png)
- Replace images in sub folder to app > src > res > mipmap-xxx

_**18. Change Package Name to upload to Play Store**_
- Change package name as you want
- Following this guide https://www.youtube.com/watch?v=dMK-RBVLeIY
- Remember: do not rename "com" package