![](bbox=[0.146, 0.098, 0.853, 0.229])

# FIGURE 7.1 Internet-based credential providers.

![](bbox=[0.146, 0.285, 0.853, 0.513])

# FIGURE 7.2 Steps in authentication and access.

issued by the credential provider, will be used to access the information at each of the resource providers.

Figure 7.2 shows one possible sequence of steps involved in authenticating and accessing resources at the resource provider by the user. These steps assume that the user has already obtained appropriate credentials from the credential provider. In the first step shown in the process, the user requests a resource from the resource provider. As a second step, the provider asks the user to provide their credentials. The user responds with the credentials previously provided by the credential provider. In the next step, the resource provider sends the information to the credential provider in order to validate the credentials. When the credentials are validated, access to the resource is provided.

There are variations in the sequence of steps that can be used when the resource provider is not trusted. An alternative sequence is shown in Figure 7.3. In this sequence, the user does not provide the credentials to the resource provider directly. Instead, the resource provider directs the user to obtain an authorization token from the credential provider. The user obtains the authorization token from the credential provider, which would be valid for a limited amount of time. The authorization token is presented to the