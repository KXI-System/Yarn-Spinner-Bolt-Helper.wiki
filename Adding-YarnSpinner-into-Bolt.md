This page is for those who don't know how to install custom plugins within Bolt, and want to use YarnSpinner with Bolt regardless if they want to use the Helper Addon.

> These are written assuming a new Unity project, but can be adapted for an existing project.

## Install YarnSpinner and Bolt

Install YarnSpinner and Bolt into your project as normal, no special setup needed. Refer to each plugins documentation separately on how to do so, the order does not matter.

> The Helper Addon is made with [YarnSpinner v1.2.6](https://github.com/YarnSpinnerTool/YarnSpinner-Unity/releases/tag/v1.2.6) and support for any future version of YarnSpinner is not planned.

## Add YarnSpinner Assemblies and Types into Bolt

> This step can be done during Bolt's initial setup assuming YarnSpinner is installed first

1. Re-enter Bolt's setup by going to `Tools > Bolt > Setup Wizard`

2. On the **Assemblies** step, scroll down to the bottom and the following namespaces:
```
YarnSpinner
YarnSpinner.Unity
```
If you are planning on using the scripts from the example project then also add `YarnSpinner.Unity.Example`

3. On the **Type Options** add in the following:
```
Value (in Yarn)
Value.Type (in Yarn)
YarnProgram
YarnTranslation
YarnCommandAttribute
```
> You may add additional types from YarnSpinner as well if you need them.

4. Hit **Generate** and you should be good to go!

## Installing the Helper Addon

1. [Download](https://github.com/KXI-System/Yarn-Spinner-Bolt-Helper/releases) the latest release and install it into your project

2. Rebuild Unit options `Tools > Bolt > Built Unit Options)`

3a. Attach `BoltYarnSpinnerHelper.cs` under `YS Bolt Helper\Runtime\Scripts` to the same GameObject that has your `DialogueRunner.cs` for YarnSpinner.

OR

3b. Use the `Dialogue & BoltHelper` prefab under `YS Bolt Helper\Runtime\Prefabs` instead of the Dialogue prefab provided by YarnSpinner

4. If you aren't using the `BoltDialogueUI.cs` but rather the default `DialogueUI.cs` then make sure to setup some events.

* Add the `TriggerOnLineUpdate` function on `BoltYarnSpinnerHelper.cs` to the **OnLineUpdate** event as a dynamic string.
* Add the `TriggerOnCommand` function on `BoltYarnSpinnerHelper.cs` to the **OnCommand** event as a dynamic string.

**Do Not** Add the functions as a static call, otherwise they will fail to work.