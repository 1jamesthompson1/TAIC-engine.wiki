This program and project will have two distinct users.  
- The first will only want ot use the webapp. If you are this person then go [here](#webapp-user-instructions) for a basic guide on using the webapp.

- The second will be interested in runing the program locally and running the engine for themselves. You should read the [technical instructions](#technical-instructions).

# Technical instructions

There are two distinct parts to this project and so running them are distnct operations. See more about the structure of the program [here](How-this-project-works#architecture).

Both of them however run using poetry scripts. So it will look something like `poetry run <script name>`

There is also a configuration file that can be found in [`config.yaml`](#configuration)

## Configuration

This file is used to configure both the engine and the viewer. It helps them be on the same page. 

There are currently three sections.  

### download

This is where you control what the engine will download.

There are three things you might want to change.

- The year range. This can be changed by simply updating the start and ending range.
- How many reports per year. This is the count of how many reports to download per year per mode.
- The modes you want to analyse. There are three support modes, 'a' for aviation, 'r' for rail and 'm' for marine. It is important that when adding or removing modes that you keep the correct list syntax as seen.

### output

This is just instructions on the format of the output and should not needed to be changed

### validation

This is also just instructions on the format of the validation and should not need to be changed.

## engine

A complete run through can be done by running the following command:
```
poetry run engine -t all
```

The engine is split into multiple sections. For information about these steps please run `poetry run engine --help`. 

Then if you want to run a specific section or do the cost calculation then you have to run the command with the correct arguments. For example to run the summarization cost calculation you would run:
```
poetry run engine -t summary -c
```

Note that in the cli you can only tell the engine what to do not how to do it. All the configuration can be found in the [config file](#configuration).

## viewer

The viewer is a bit different. Currently the webapp is hosted in a heroku app and can be found on on the homepage of the repo but while we are in development it can be run locally.

To run the viewer app you need to run the following command:
```
poetry run viewer
```

This will then open on a local server and you can view the app in your browser. You will need to visit your terminal (Ctrl + ` in vscode) and copy the url into your browser. IT will look something like this:
> (taic-report-engine-py3.11) PS C:\Users\James\code\TAIC-report-summary> poetry run viewer
INFO:     Will watch for changes in these directories: ['C:\\Users\\James\\code\\TAIC-report-summary\\viewer']
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [5696] using WatchFiles
INFO:     Started server process [21020]
INFO:     Waiting for application startup.
INFO:     Application startup complete.

So you will need to either click on or copy the url into your browser. In this case it would be `http://127.0.0.1:8000`

It is important to note that you can update the output file in the viewer with the recent engine output. This manual step was made so that the public webapp demo had to be explicitly updated.


# Webapp user instructions
