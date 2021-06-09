## **Create a .NET 5 Web App in the Portal**

The first option you must create and deploy a .NET 5 application is directly through the portal for both Windows and Linux apps. You will create a Web App like you normally would (see [tutorial](https://docs.microsoft.com/azure/app-service/quickstart-dotnetcore?pivots=platform-linux) for more details).

When selecting the runtime stack you will see an option to choose .NET 5 (Early Access).

<img src="https://azure.github.io/AppService/media/2020/11/net5_2.png" width="400">


Choose this option when creating your application, review your web app configuration and create the .NET 5 web app.


## **Deploying via CLI**

Another option to create a Web App with a .NET 5 runtime is through the Azure CLI with the `az webapp create` and `az webapp up` commands. Before you run these commands, make sure you are up to date on the most recent version of the Azure CLI first.


1. Once you are on the latest version, you can run `az webapp list-runtimes -linux` or `az webapp list-runtimes` (for windows) and you will find **“DOTNET|5.0”** in the list of available runtimes.
2.  Next run the following command to create a web app with a .NET 5 runtime. 
```bash
 az webapp create -g MyResourceGroup -p MyPlan -n MyUniqueAppName --runtime "DOTNET |5.0" --deployment-local-git
```

3. Verify that your web app was created on the Azure portal

You may also use the `az webapp up` command to deploy to App Service, which allows you to deploy your code quickly from a local workspace where the code is present.

1. Use the az login command to login into Azure
2. Go to the source of where your code is and run the command where your code is located (for .NET apps, this is where the .csproj is located).
```bash
az webapp up -n myUniqueAppName
```

This will deploy your .NET 5 application directly to App Service. For more arguments and examples of `az webapp up`, please see the[ documentation](https://docs.microsoft.com/cli/azure/webapp?view=azure-cli-latest#az_webapp_up).
