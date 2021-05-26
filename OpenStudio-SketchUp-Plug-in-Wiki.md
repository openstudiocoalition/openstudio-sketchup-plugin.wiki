# Installation

1. Install [OpenStudio Application](https://github.com/openstudiocoalition/OpenStudioApplication/)
2. Download openstudio.rbz plugin
3. Launch SketchUp desktop client. Navigate to: Window -> Extension Manager -> Install Extension -> Browse to openstudio.rbz
4. A dialog box will prompt for root path of OpenStudio Application, e.g. 'C:\openstudioapplication-1.0.1'. It should automatically populate if the OpenStudio Application was installed to the default location.
5. SketchUp should now load the extension.

# Troubleshooting

1. If SketchUp will not launch because of the OpenStudio SketchUp Plug-in, try removing the OpenStudio settings from your SketchUp Preferences.
    1. Windows location: `C:\Users\<username>\AppData\Local\SketchUp\SketchUp 2021\SketchUp\PrivatePreferences.json`
    2. Mac location: `/Users/<username>/Library/Application Support/SketchUp 2021/SketchUp/PrivatePreferences.json`

# OpenStudio SketchUp Plug-in Version Compatibility Matrix

See the [OpenStudio Application Version Compatibility Matrix](https://github.com/openstudiocoalition/OpenStudioApplication/wiki/OpenStudio-Application-Version-Compatibility-Matrix) for more information about OpenStudio Application versions.

| Plug-in Version | Ruby  | SketchUp Version                     |
| --------------- | ----- | ------------------------------------ |
| v1.2.0          | 2.7.1 | SU 2021-2021, OS App 1.2.0 or higher |
| v1.1.0          | 2.5.5 | SU 2019-2020, OS App 1.1.0 or higher |
| v1.0.1          | 2.5.5 | SU 2019-2020, OS App 1.0.1 or higher |
| v1.0.0          | 2.5.5 | SU 2019-2020, OS App 1.0.0 or higher |

The OpenStudio SketchUp Plug-in v1.0.0 and above may work with SketchUp 2017 and OS 2.9.1.  However, this configuration is not tested or supported.