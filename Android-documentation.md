# Overview

This page explains on how to integrate and use the dynamic app config library in your Android application.


## Add activities to manifest

The dynamic app config library contains activities for its user interface (the selection and edit menus) which need to be added to the manifest. Add these 3 lines to your Android manifest file (they support rotation changes):
        
    <activity android:name="com.crescentflare.dynamicappconfig.activity.ManageAppConfigActivity"/>
    <activity android:name="com.crescentflare.dynamicappconfig.activity.EditAppConfigActivity"/>
    <activity android:name="com.crescentflare.dynamicappconfig.activity.AppConfigStringChoiceActivity"/>
      
        
## Add custom model and manager

The best way to use the library is to define a custom model (which contains the dynamic settings for the selected configuration) and a custom manager to return this model. Define these values as public variables or private variables with getters and setters:

    public class ExampleAppConfigModel extends AppConfigBaseModel {
        private String name = "Production";
        private String apiUrl = "https://production.example.com/";
    
        public String getName() {
            return name;
        }
    
        public void setName(String name) {
            this.name = name;
        }
    
        public String getApiUrl() {
            return apiUrl;
        }
    
        public void setApiUrl(String apiUrl) {
            this.apiUrl = apiUrl;
        }
    }

A model always assumes a production configuration (as in, the settings inside can be used safely for a Google Play submission build). A custom manager returning this model would look like this:

    public class ExampleAppConfigManager extends AppConfigBaseManager {
        public static ExampleAppConfigManager instance = new ExampleAppConfigManager();
    
        @Override
        public AppConfigBaseModel getBaseModelInstance() {
            return new ExampleAppConfigModel();
        }
    
        public static ExampleAppConfigModel currentConfig() {
            return (ExampleAppConfigModel)instance.getCurrentConfigInstance();
        }
    }

The manager is a singleton and can be referenced everywhere. The currentConfig method has been made for convenience (to reduce casting code elsewhere). When having a lot of settings, the AppConfigModelCategory annotation can be used to group certain settings together.


## Configuration overrides

Customized configurations are specified in JSON. For the above model, this file could look like this:

    [
        {
            "name": "Test server",
            "apiUrl": "https://test.example.com/"
        },
        {
            "name": "Production"
        }
    ]
    
As a result, there are 2 configurations to choose from. One for testing and one for production. The apiUrl setting is not specified for production, it will use the default value of the app config model.


## Initialization

To finish integration, the library needs to be initialized. In your class derived from Application, in the onCreate method, add the following code:

    AppConfigStorage.instance.init(this, ExampleAppConfigManager.instance);
    AppConfigStorage.instance.setLoadingSourceAssetFile("appConfig.json");
    
This will tell the library to use the custom manager class and specifies the file containing the configuration overrides. At this moment no file is loaded yet (and performance is not impacted). It will be loaded when the configuration selection menu is opened.


## Config selection

In your main activity you can start the app configuration menu to allow yourself or testers to choose a configuration (or make adjustments). Start it with the following code:

    ManageAppConfigActivity.startWithResult(this, 1000);
     
The last parameter (1000) is the result code, which can be checked in onActivityResult. There is also a listener available which is called when a different configuration is selected. Check the example for more details.


## Global settings

You can also define global settings in the custom model. These are globally available within every configuration that you use and are changed from the main selection menu. For example a log enabled setting would be defined as this:

    @AppConfigModelGlobal
    public boolean logEnabled = false;

Global settings can also be grouped using the AppConfigModelCategory annotation.


## Custom plugins

If you're using additional developer tools (like a logging utility), it's now possible to integrate them with the app config library by making them accessible from the selection menu. Create a new class, implementing the AppConfigPlugin interface like this:

    public class ExampleAppConfigPlugin implements AppConfigPlugin {
        @Override
        public String displayName() {
            return "Example plugin"; // The name of the plugin
        }

        @Override
        public String displayValue() {
            return null; // Optional: add a plugin value, shown next to the plugin name
        }

        @Override
        public boolean canInteract() {
            return true; // Return true if the plugin item should be tappable
        }

        @Override
        public boolean canEdit() {
            return false; // Return true if the plugin supports an edit action with a long press
        }

        @Override
        public void interact(Activity fromActivity) {
            fromActivity.startActivity(new Intent(fromActivity, ExamplePluginActivity.class));
        }

        @Override
        public void edit(Activity fromActivity) {
            // Called when long pressing on the plugin to start a new edit activity for example
        }
    }

When the plugin is ready, it needs to be added to the app config manager, for example:

    ExampleAppConfigManager.instance.addPlugin(new ExampleAppConfigPlugin());
