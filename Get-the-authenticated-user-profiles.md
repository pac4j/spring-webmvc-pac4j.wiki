You can get the profile(s) of the authenticated user using the `ProfileManager`.

**>> Read the [documentation](http://www.pac4j.org/docs/profile-manager.html) of the `ProfileManager` component**.

Example:

```java
WebContext context = new JEEContext(request, response);
ProfileManager manager = new ProfileManager(context);
Optional<UserProfile> profile = manager.getProfile();
```

While you can build the `JEEContext` and the `ProfileManager`, you may also inject them.

First, you must register the components:

```java
@ComponentScan(basePackages = "org.pac4j.springframework.component")
```

or

```java
@Import(ComponentConfig.class)
```

Then, you can inject the `ProfileManager` (and the `JEEContext`):

```java
@Autowired
private ProfileManager profileManager;
```
