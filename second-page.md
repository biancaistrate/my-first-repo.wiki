# Other authentication methods
## Article version
### In this article
Basic Authentication
Working with two-factor authentication
You can use basic authentication for in a non-production environment.

While the API provides multiple methods for authentication, we strongly recommend using OAuth for production applications. The other methods provided are intended to be used for scripts or testing (i.e., cases where full OAuth would be overkill). Third party applications that rely on GitHub for authentication should not ask for or collect GitHub credentials. Instead, they should use the OAuth web flow.