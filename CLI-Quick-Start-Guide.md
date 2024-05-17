# CLI Tool

To get started, you need a plugin, that adds rules. FSGE doesn't come with any shipped. That is to make sure, the software doesn't come with any bload.

This post expects you already downloaded the program and have a terminal open with the folder, where the program is located is.

## Installing a plugin
While this may sound complicated, its anything but.

For this example we use a plugin made for the Unity-Style Guide from Justin Wasilenko, but this can be changed with no issue.

To install a plugin, simply run:
```bash 
fsge-cli.exe plugins install https://github.com/Neintonine/fsge-justinwasilenkounity/releases/download/v0.1/fsge-justinwasilenkounity.dll
```

You will be asked, if you want to download the file to the plugins folder.

To validate the download was successful, run:
```bash
fsge-cli.exe plugins list
```

The result should look like this:
```
<YOUR INSTALL FOLDER>\plugins
└── fsge-justinwasilenkounity.dll: fsge-justinwasilenkounity, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
```

## Creating a config file
The config file specifies what rulesets are being used.

For that simply `cd` to the directory, you want to check and run:
```bash
<YOUR INSTALL FOLDER>\fsge-cli.exe config list
```
This will show you presets you can use to create your config with.

To create the config run:
```bash
<YOUR INSTALL FOLDER>\fsge-cli.exe config create [PRESET]
```
And you will find a brand new JSON-file called '.fsge-config'. (If it doesn't show up, check if you have enabled, that you can see invisible files.)
That file contains the information, about what ruleset should be applied.

## Running the check
Now finally you can just run:
```bash
<YOUR INSTALL FOLDER>\fsge-cli.exe check
```

This will run the check and give you the result from it. When no errors were found, the exit code is 0, otherwise 1.

***
### Pro-Tip
I would recommend setting up an environment variable, so you don't have to keep track, where the file is up to. 