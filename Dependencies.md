You need to add the required dependencies:
 
- the `spring-webmvc-pac4j` library (<em>groupId</em>: **org.pac4j**, *version*: **8.0.4**)
- the appropriate `pac4j` [submodules](http://www.pac4j.org/docs/clients.html) (<em>groupId</em>: **org.pac4j**, *version*: **6.5.9**): `pac4j-oidc` for OpenID Connect support, `pac4j-saml` for SAML2 support, `pac4j-jwt` for JWT support, etc.

All released artifacts are available in the [Maven central repository](http://search.maven.org/#search%7Cga%7C1%7Cpac4j).
