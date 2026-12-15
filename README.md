# Generate dynamic configurations with Okteto

This sample shows how to configure an app with Okteto to generate a dynamic configuration at deploy time and from developer-defined [Okteto Variables](https://www.okteto.com/docs/application-environments/okteto-variables/). 

To try it:
1. Login to your Okteto instance, and [add a variable](https://www.okteto.com/docs/application-environments/okteto-variables/#in-the-okteto-ui) called `MY_NAME` with your name.
2. Deploy the application via the [deploy dialog](https://www.okteto.com/docs/application-environments/deploy/#deploying-from-the-okteto-ui), pointing to this Git repository.
3. Check the application's logs and verify that the right values are printed.
