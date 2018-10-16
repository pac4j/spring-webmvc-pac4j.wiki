### 1) Retrieve the user profile(s) thanks to the `J2EContext` and `ProfileManager`

You can get the profile of the authenticated user using `profileManager.get(true)` (`false` not to use the session, but only the current HTTP request).
You can test if the user is authenticated using `profileManager.isAuthenticated()`.
You can get all the profiles of the authenticated user (if ever multiple ones are kept) using `profileManager.getAll(true)`.

Example:

```java
WebContext context = new J2EContext(request, response);
ProfileManager manager = new ProfileManager(context);
Optional<CommonProfile> profile = manager.get(true);
```

The retrieved profile is at least a `CommonProfile`, from which you can retrieve the most common attributes that all profiles share. But you can also cast the user profile to the appropriate profile according to the provider used for authentication. For example, after a Facebook authentication:

```java
FacebookProfile facebookProfile = (FacebookProfile) commonProfile;
```

### 2) Retrieve the user profiles using the `WebSecurityHelper` or the `RestSecurityHelper`

First, you must register the helpers components:

```java
@ComponentScan(basePackages = "org.pac4j.springframework.helper")
```

or

```java
@Import(HelperConfig.class)
```

Then, for a web application, you can inject the `WebSecurityHelper`:

```java
@Autowired
private WebSecurityHelper webSecurityHelper;
```

or for a REST API, you can inject the `RestSecurityHelper`:

```java
@Autowired
private RestSecurityHelper restSecurityHelper;
```

With the injected helper, you can get the user profile(s) (as well as the `J2EContext` and `ProfileManager`):

```java
@Autowired
private WebSecurityHelper webSecurityHelper;

@RequestMapping("/index.html")
public String index(final Map<String, Object> map) throws HttpAction {
   map.put("profiles", webSecurityHelper.getProfiles());
   final J2EContext context = webSecurityHelper.getJ2EContext();
   map.put("sessionId", context.getSessionStore().getOrCreateSessionId(context));
   return "index";
}
```
