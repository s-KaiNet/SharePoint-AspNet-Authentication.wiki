Low trust scenario works if you are developing against SharePoint Online or on-premise, configured in low trust.   
This wiki page describes configuration required in order to run `SPAddin.Core.UrlPath` in low trust.   

## Configuration

 1. Open SharePoint Online app registration page, `https://contoso.sharepoint.com/sites/dev/_layouts/15/appregnew.aspx`
 2. Click on 'Generate' for Client id and Client Secret.  
 For Title enter `SPAddin.Core.UrlPath`.  
 For App Domain enter `localhost:44390` if you are going to deploy using IIS Express (F5 from visual studio). If you want to deploy it on full IIS, enter domain from IIS web site you are created (or going to create).   
 For Redirect URI enter any url, for example `https://some.url`  
 Click on "Create".
 3. Save generated Client Id and Client Secret. 
 4. In Visual Studio open `SPAddin.Core.SharePoint.UrlPath/AppManifest.xml` and set   
    ```
    <RemoteWebApplication ClientId="<Client Id from step #3>" />
    ```
 5. If you are going to deploy using IIS Express with Visual Studio, leave `StartPage` inside `AppManifest.xml` unchaged. If you are using full IIS and another url, update `StartPage` accordingly. 
 6. In Visual Studio, left click on `SPAddin.Core.SharePoint.UrlPath` project, then in the top menu View -> Properties Window. Update `Site URL` to point to your SharePoint developer site, i.e. `https://contoso.sharepoint.com/sites/dev`
 7. Right click on `SPAddin.Core.SharePoint.UrlPath` -> Deploy. Wait for the add-in to be deployed. After deployment your browser will be launch with the add-in trust page. Click on "Trust it" and you will be redirected to your app. For now it doesn't work, because we didn't configured web application yet, so it's ok. Now we need to update properties for corresponding web application and run it.
 8. Open `appsettings.json`. Update `SharePoint:ClientId` and `SharePoint:ClientSecret` properties from step `#3`. 
 9. Update `ConnectionStrings:Addin` to point to your local SQL Server. 
 10. Under Package manager console run `Update-Database`.
 12. Right click on `Web/SPAddin.Core.UrlPath` -> Set as Start up project.
 13. Inside Visual Studio Press F5 (or deploy to IIS and run from there).
 14. You will see a blank page. That's ok, since we are not in SharePoint context. For you project you can add more meaningful exception UI or message. 
 15. On SharePoint site, `https://contoso.sharepoint.com/sites/dev` go to All site contents and click on your app. 
 16. Your app should be loaded. Explorer different functions using top menu. Also database `SPAddIn-Core-UrlPath` should be update with new host value. 