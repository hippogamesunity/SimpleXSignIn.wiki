### Welcome to Simple X Sign-In wiki!
The asset provides X (Twitter) sign-in with OAuth 2.0 for Android, iOS, Windows, macOS, Universal Windows Platform (UWP) and WebGL apps made with Unity.

### Benefits
* Cross-platform user auth for cross-platform games and apps
* No plugins, no 3rd party libs, no dependencies
* No impact to build size
* Get access tokens to make X API calls
* More security for client-server apps (get an access token on a client, get all user data on a server to avoid **tampering**)
* [SFSafariViewController](https://developer.apple.com/documentation/safariservices/sfsafariviewcontroller) is used on iOS (required by App Store review)
* Deep linking for Windows (UNITY_STANDALONE_WIN)

### Terminology
* `URI` is a uniform resource identifier.
* `URL` is a uniform resource locator. URL is the subset of URI, it identifies the web address or location of a unique resource.
* `Custom URI scheme` is the first part of URI before `:`, it's used to determine an app that should be activated with **deep linking**. The second part of a URI is `path`, it can be used to pass additional parameters to the app. For example, `simple.oauth:/oauth2/x` has `simple.oauth` scheme and `/oauth2/x` path. Note that `path` should begin with a single slash, which is different from regular HTTP URLs.
* `Protocol` for Universal Windows Platform is the same thing as `Custom URI scheme` for Android and iOS.
* `OAuth` is [Open Authorization](https://oauth.net/) protocol.
* X`Authorization Endpoint` is XOAuth service where users can safely sign in.
* `Redirect URI` is used by X `Authorization Endpoint` to safely return data to your app (like auth codes, access tokens).
* `OAuth Redirect` is a process of passing parameters with `Redirect URI`, it's considered to be a more secure way to transfer data.
* `Authorization Middleware` is my implementation of an intermediary between X and your app. It's used to workaround WebGL platform limitations.

### Understanding how it works
* Generic workflow (for platforms that support deep linking):
	- Your app navigates users to X `Authorization Endpoint` using a default web browser (embedded webviews are not allowed)
	- Users perform sign-in using their login and password
	- X `Authorization Endpoint` redirects users to `Redirect URI` (this can be a deep link when possible) and provides an authorization `code` to the app (as URI parameters)
	- The app is activated and obtains `code` 
	- The app exchanges `code` for `access token`
	- The app requests user data with `access token` (ID, name, email and other data according access scope defined)

* For **Android, iOS, macOS, Windows and Universal Windows Platform** (platforms that support deep linking):
	- `Redirect URI` is a deep link which activates the app and provides `code` in URI parameters

* Middleware flow for **WebGL** and **Editor** (platforms don't support deep linking and loopback):
	- `OAuth Redirect` to `Authorization Middleware` is used to temporary save `code`
	- The app obtains `code` from `Authorization Middleware` with a POST request
	- Further workflow is the same (exchanging `code` for `access token`, requesting user data)

### Preconditions
* For **Android, iOS, macOS, Windows and UWP** (platforms that support deep linking): **COME UP WITH** your `Custom URI scheme` (or `Protocol`). It MUST contain the period symbol `.` and small alphanumeric symbols only (no spaces, no undercores). In my example it is `simple.oauth`, but it can be ` jelly.bean` (**note** that `Custom URI scheme` is not the same as your actual package name or bundle id).
* For **Android, iOS, UWP**: enable deep linking as described in Unity [documentation](https://docs.unity3d.com/Manual/deep-linking.html) or as described below.
* For **Android**: create `AndroidManifest.xml` inside `Assets/Plugins/Android/`, **SET** your `Custom URI scheme` inside, like `<data android:scheme="simple.oauth" />`. You can use `AndroidManifestExample.xml` from the asset as an example, just copy, rename and edit. **AGAIN, DON'T FORGET TO REPLACE** `simple.oauth` with your `Custom URI scheme`!
* For **iOS and macOS**: navigate to `Player Settings > Other > Configuration` and add your `Custom URI scheme` to `Supported URL schemes`. In Xcode, make sure that the URL scheme is added ([Register your URL scheme](https://developer.apple.com/documentation/xcode/defining-a-custom-url-scheme-for-your-app#Register-your-URL-scheme)).
* For **Universal Windows Platform**: navigate to `Player Settings > Publishing Settings` and set `Protocol` (it **MUST** contain a period symbol, for example `simple.oauth`), then enable `InternetClient` in `Capabilities`.
* For **Windows**: refer to [Settings for Windows](https://github.com/hippogamesunity/SimpleXSignIn/wiki/Settings-for-Windows) section

### Setup steps
1) Visit [X Developer Portal](https://developer.twitter.com/en/portal/dashboard) and register
2) Create a new app if needed (there may be a default app already, just rename it)
3) Go to `Keys and tokens > OAuth 2.0 Client ID and Client Secret`, copy and save them
4) Navigate to `User authentication settings`
	* Set `App permissions` (`read` is recommended)
	* Set `Type of App` (`Native App` is recommended)
	* Set `App info > Callback URI / Redirect URL` (add `https://hippogames.dev/api/oauth/redirect` and `[Custom URI scheme]://oauth2/x` (replace the scheme by yours)
	* Add Website URL (put yours, create a one pager if needed)
	* Set `Organization name`, `Terms of service` and `Privacy policy` (optional, but recommended)
	* Press `Save`
5) Navigate to [Products](https://developer.twitter.com/en/portal/products) section and enable `X API v2`
6) Return to Unity and configure `Resources/XAuthSettings.asset`
	* Set `Client Id` and `Client Secret` obtained in step 3
	* Set `Custom Uri Scheme` (refer to `Preconditions`)
	* Make sure `tweet.read` and `users.read` added to `Access Scopes`

### Checklist
- [x] `Custom URI scheme` is picked, and it has a different value than `simple.oauth`
- [x] `Custom URI scheme` is set in 3 places: [1] X Developer Portal (Callback URI / Redirect URL), [2] Resources/XAuthSettings.asset, [3] your application manifest (AndroidManifest.xml for Android, `Supported URL schemes` for iOS, `Protocol` for UWP)
- [x] `Resources/XAuthSettings.asset` contains valid settings

### Usage
1) Check our `Example` scene and C# code of `Example.cs`
2) Create a new instance of `XAuth`, pass `XAuthSettings` to the constructor (optional)
3) Call `XAuth.SignIn` or `XAuth.GetAccessToken`
4) Create callbacks `OnSignIn` or `OnGetAccessToken`
5) Build and test
6) Write a review on the Asset Store :)

### Best practices
* Call `XAuth.SignIn` with `caching: true` to return cached `UserInfo`
* Call `XAuth.SignIn` with `caching: false` to request `UserInfo` from X
* Call `X.GetAccessToken` instead of `X.SignIn` if you need an access token only (if you need it for further API calls)
* You can use `X.SavedAuth` to get `TokenResponse` or `UserInfo` (don't forget to check all values for null)
* Call `X.SignOut` when 'Sign out` button is pressed (optional)
* Disable debug logs for production by setting `X.DebugLog = false`

### Next steps (optional)
* You can add extra access scopes in `Resources/XAuthSettings.asset`
* If you have a backend (server), send `TokenResponse` to it (to avoid tapmering user data when sending from clients to your server)
* For **Windows**, check [Settings for Windows](https://github.com/hippogamesunity/SimpleXSignIn/wiki/Settings-for-Windows)
* For **WebGL**, consider deploying your own `Authorization Middleware`
* You can use this asset with `async` methods, just refer to `XAuthAsync.cs` for examples

### Can I trust Authorization Middleware? Is it secure to use a 3rd party service?
* `Authorization Middleware` can't exchange `code` for `access token` without knowing `Client Secret`. Only the app itself can exchange `code` for `access token`.
* It's recommended to deploy your own trusted `Authorization Middleware` to handle sensitive data. Please refer to [Authorization Middleware](https://github.com/hippogamesunity/SimpleSignIn/wiki/Authorization-Middleware) article.

### Notes
* Don't use default credentials that come with the asset in production, they are for test purposes only and can be disabled/blocked
* Check [Manual cancellation](https://github.com/hippogamesunity/SimpleXSignIn/wiki/Manual-cancellation) if needed

### Known issues
* Some web browsers may block deep links by default. Test on another device or browser if redirecting doesn't happen.
* For security reasons X may allow OAuth in trusted browsers only. Requests from embedded browsers (web views) and emulators may be blocked.
* When using deep linking for **Windows**, `Force Single Instance` should be enabled in `Player Settings`.
* The App Store review team may reject your app with the reason "poor user experience" if you're using `Sign in with X` as a primary method. Implement [Sign in with Apple](https://docs.unity.com/ugs/manual/authentication/manual/platform-signin-apple) as a primary method or implement the functionality to create user accounts inside the app.
* X may temporary block API calls if you make too many of them in a short period of time.
* Refreshing access tokens doesn't work at the moment ([community](https://devcommunity.x.com/t/refresh-token-expiring-with-offline-access-scope/168899/7)). Also note that `offline.access` scope is required to receive refresh tokens.
* JWT are not supported by X.
* You can't get user emails with X API v2 ([community](https://devcommunity.x.com/t/wheres-request-email-addresses-from-users-checkbox/167229/11)), even if `Request email from users` is set in `App permissions`.

### Support
* [FAQ & Troubleshooting](https://github.com/hippogamesunity/SimpleXSignIn/wiki/FAQ-&-Troubleshooting)
* [Discord](https://discord.gg/4ht2AhW)

### Links
* [X Developer Portal](https://developer.twitter.com/en/portal/dashboard)
* [X Authentication with OAuth 2.0](https://developer.twitter.com/en/docs/authentication/oauth-2-0/user-access-token)