# Overview

This page explains on how to integrate and use the dynamic app config library in your iOS application.


## Add custom model and manager

The best way to use the library is to define a custom model (which contains the dynamic settings for the selected configuration) and a custom manager to return this model. The values are defined as variables together with a mapping implementation:

    class ExampleAppConfigModel: AppConfigBaseModel {

        var name = "Production"
        var apiUrl = "https://production.example.com/"

        override func map(mapper: AppConfigModelMapper) {
            mapper.map(key: "name", value: &name)
            mapper.map(key: "apiUrl", value: &apiUrl)
        }

    }

A model always assumes a production configuration (as in, the settings inside can be used safely for an App Store submission build). When having a lot of settings, the category parameter can be specified in each mapping call to make the app config group certain settings together. A custom manager returning this model would look like this:

    class ExampleAppConfigManager: AppConfigBaseManager {

        static let shared = ExampleAppConfigManager()
    
        override func obtainBaseModelInstance() -> AppConfigBaseModel {
            return ExampleAppConfigModel()
        }
    
        static func currentConfig() -> ExampleAppConfigModel {
            return shared.currentConfigInstance() as! ExampleAppConfigModel
        }

    }

The manager is a singleton and can be referenced everywhere. The currentConfig method has been made for convenience (to reduce casting code elsewhere).


## Configuration overrides

Customized configurations are specified in a plist file. For the above model, this file could look like this:

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
        <array>
            <dict>
                <key>name</key>
                <string>Test server</string>
                <key>apiUrl</key>
                <string>https://test.example.com/</string>
            </dict>
            <dict>
                <key>name</key>
                <string>Production</string>
            </dict>
        </array>
    </plist>
    
As a result, there are 2 configurations to choose from. One for testing and one for production. The apiUrl setting is not specified for production, it will use the default value of the app config model.


## Initialization

To finish integration, the library needs to be initialized. In your app delegate, in the didFinishLaunchingWithOptions method, add the following code:

    AppConfigStorage.shared.activate(manager: ExampleAppConfigManager.shared)
    AppConfigStorage.shared.setLoadingSourceAsset(filePath: Bundle.main.path(forResource: "AppConfig", ofType: "plist"))
    
This will tell the library to use the custom manager class and specifies the file containing the configuration overrides. At this moment no file is loaded yet (and performance is not impacted). It will be loaded when the configuration selection menu is opened.


## Config selection

In your main view controller you can start the app configuration menu to allow yourself or testers to choose a configuration (or make adjustments). Start it with the following code:

    AppConfigManageViewController.launch()
     
There is also an observer available which is called when a different configuration is selected. Check the example for more details. It will also show you how to open the configuration screen when shaking the device.


## Global settings

You can also define global settings in the custom model. These are globally available within every configuration that you use and are changed from the main selection menu. For example a log enabled setting would be defined in the mapper as this:

    mapper.map(key: "logEnabled", value: &logEnabled, global: true)

Global settings can also be grouped using the optional category parameter as well.


## Custom plugins

If you're using additional developer tools (like a logging utility), it's now possible to integrate them with the app config library by making them accessible from the selection menu. Create a new class, implementing the AppConfigPlugin protocol like this:

    class ExampleAppConfigLogPlugin : AppConfigPlugin {
    
        func displayName() -> String {
            return "Example plugin" // The name of the plugin
        }
    
        func displayValue() -> String? {
            return nil // Optional: add a plugin value, shown next to the plugin name
        }
    
        func canEdit() -> Bool {
            return false // Return true if the plugin allows an edit action by swiping the plugin cell
        }

        func interact(fromViewController: UIViewController) {
            fromViewController.navigationController?.pushViewController(ExamplePluginViewController(), animated: true)
        }

        func edit(fromViewController: UIViewController) {
            // If the plugin supports an edit action, a new view controller could be launched here for example
        }

    }

When the plugin is ready, it needs to be added to the app config manager, for example:

    ExampleAppConfigManager.shared.addPlugin(ExampleAppConfigLogPlugin())
