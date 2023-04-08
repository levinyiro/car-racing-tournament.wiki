## Secret in API
https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-6.0&tabs=windows

secret:
https://itbackyard.com/how-to-manage-secrets-in-net-locally-and-on-github/
```sh
dotnet user-secrets init
dotnet user-secrets set connection_string "***"
```

## Consequences:
on azure api I had to add connection string to "application settings", not to the "connection strings" tab:

![Image](https://user-images.githubusercontent.com/44240562/230733649-80e2eda3-8bc0-431a-bf26-bde1209de264.png)

and in web I have to add this parameter with false value:
```SCM_DO_BUILD_DURING_DEPLOYMENT```: ```false```

![Image](https://user-images.githubusercontent.com/44240562/230733999-a9e578cf-aa3d-425b-88be-fd1ff33216ec.png)

and in general settings tab:
```pm2 serve /home/site/wwwroot --no-daemon --spa```

![Image](https://user-images.githubusercontent.com/44240562/230734040-689f039e-5767-4bc8-b758-29de238840cb.png)
