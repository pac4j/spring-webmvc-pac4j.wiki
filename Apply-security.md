## 1) Protect the URLs with the `SecurityInterceptor`

You can protect (authentication + authorization) the URLs of your web application/services by using the `SecurityInterceptor`.

**>> Read the [documentation](http://www.pac4j.org/docs/security-filter.html) to understand its behavior and the available options.**

#### Spring context file:

``` xml
<mvc:interceptors>
    <mvc:interceptor>
        <mvc:mapping path="/facebookadmin/*" />
        <bean class="org.pac4j.springframework.web.SecurityInterceptor">
            <constructor-arg name="config" ref="config" />
            <constructor-arg name="clients" value="FacebookClient" />
            <constructor-arg name="authorizers" value="admin" />
        </bean>
    </mvc:interceptor>
    ...
```

#### Spring configuration class:

``` java
@Configuration
@ComponentScan(basePackages = "org.pac4j.springframework.web")
public class SecurityConfig extends WebMvcConfigurerAdapter {

    @Autowired
    private Config config;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new SecurityInterceptor(config, "FacebookClient", "admin")).addPathPatterns("/facebookadmin/*");
        ...
    }
}

```

Notice that you can also use the smart builder (which accepts almost any parameter type and number): `SecurityInterceptor.build(config,
            "FacebookClient", new CustomAuthorizer());`.

## 2) Check the user roles via the `@RequireAnyRole` and the `@RequireAllRoles` annotations

First, you must register the annotations and the components:

```java
@ComponentScan(basePackages = { "org.pac4j.springframework.annotation", "org.pac4j.springframework.component" })
```

or

```java
@Import({ComponentConfig.class, AnnotationConfig.class})
```

Then, you can use the `org.pac4j.springframework.annotation.RequireAnyRole` or `org.pac4j.springframework.annotation.RequireAllRoles` annotations:

```java
@RequestMapping("/facebookadmin/index.html")
@RequireAnyRole("ROLE_ADMIN")
public String facebookadmin(final Map<String, Object> map) {
    return protectedIndex(map);
}
```

If the user is not authenticated, a 401 response is returned; if the user is authenticated but does not have the required roles, a 403 response is returned (by the `DefaultHttpActionExceptionResolver`). You can still handle the `UnauthorizedAction` and `ForbiddenAction` exceptions yourself via an `@ExceptionHandler` method, which keeps precedence.
