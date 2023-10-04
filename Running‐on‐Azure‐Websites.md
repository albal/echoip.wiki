# Welcome to the **echoip** wiki!

This page gives you basic steps on how to run Echoip (ifconfig Docker image) with on Azure Websites

Create a new App Service on Azure with the following details: 
1. Select your subscription and resource group
2. Use a unique name and for publish select `Docker Container`
3. Select `Linux` for the Operating System
4. Select the region
5. Create a new free Linux plan or use an existing one (this will give you 60 minutes CPU time a day which is fine for a private deployment)
6. Select `Next: Docker >` for the next page
7. Keep `Single Container` for the options
8. For Image Source select `Docker Hub`
9. Keep the Access Type as `Public`
10. Enter `mpolden/echoip` for the image
11. Pass `-H x-client-ip` for the startup command (this is required so that we can determine the client IP from the proxy before our website docker image)
12. Hit review and create and wait for the website to be created
13. When it is created go to the `Configuration` option below `Settings` in the left hand pane and add a new application setting called `WEBSITES_PORT` with the value `8080` - don't forget to press `Save` at the top of the page.  Then wait for the website to reload.

You should now be able to query your own echoip instance with the url given on the `Overview` page.
