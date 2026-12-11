# Spring Authorization Server — Password Grant Extension Demo

A Gradle multi-project sample demonstrating a custom Resource Owner Password Credentials (password) grant extension across an authorization server, resource server, and client.

## Project modules

1. `SpringAuthorizationServer`
2. `SpringResourceServer`
3. `SpringAuthorizationServerClient`

## Key implementation classes

The authorization server includes custom components for the grant flow:

- `OAuth2ResourceOwnerPasswordAuthenticationConverter`
- `OAuth2ResourceOwnerPasswordAuthenticationToken`
- `OAuth2ResourceOwnerPasswordAuthenticationProvider`

The client includes WebClient configuration for passing context attributes associated with the sample grant implementation.

## Technology and setup

- Java 17
- Spring Boot 2.7.11
- Spring Authorization Server 0.4.2
- Gradle multi-project build

Configuration is maintained in the individual module application properties files. Review each module's context path, ports, credentials, and service URLs before starting the applications.

## Important security context

The Resource Owner Password Credentials grant is legacy and is not recommended for new OAuth2 systems. For modern browser and mobile applications, prefer Authorization Code with PKCE. Treat this repository as an educational example of custom authentication-provider extension points, not as a recommended production architecture.

## Attribution

This project is based on the Spring Authorization Server sample ecosystem. Preserve the original authors' notices and applicable licenses when modifying or redistributing the code.

## Status

Legacy learning/demo project. Upgrade dependencies and replace the grant flow before any real-world deployment.