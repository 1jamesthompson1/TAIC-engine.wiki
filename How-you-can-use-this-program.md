This program and project will have two distinct users.  
- The first will only want ot use the webapp. If you are this person then go [here](#webapp-user-instructions) for a basic guide on using the webapp.

- The second will be interested in runing the program locally and running the engine for themselves. You should read the [technical instructions](#technical-instructions).

# Technical instructions

There are two distinct parts to this program and so running them are distnct operations. See more about the structure of the program [here](How-this-project-works#architecture) which I would recomend to atleast skim over.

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

The webapp has a demo hosted that is a good example of what the project can do. The current hosted url can be found on the homepage of the repository.

The webapp will look like this to the user who opens it up:
![image](https://github.com/1jamesthompson1/TAIC-report-summary/assets/103026808/06960684-421d-4b2a-9f7f-37a251dc15ef)

## Searching 

Searching can be done using the search box, just type your query and press enter or click on the 'search' button.

This will search the reports and associated summaries for matches.

### Advance queries

Basic support for advance queries is added.The support operators are:
- AND for example "fire AND death" will look for the word fire and death anywhere in the report texts
- OR for example "capsize OR broaching" will look for the reports that mention either capsizing or broaching
- exact searching for example '"burnt vessel"' will search only for that exact phrase.
- exlusion for example "-not burnt vessel" will search for only burnt vessel without a not at the front
- wildcard for exmaple "burn*" will search for 'burning', 'burnt' and 'burner' (among other words)

## Filtering

To help reduce the returned reports you can filter out many of the reports using various criteria.

![image](https://github.com/1jamesthompson1/TAIC-report-summary/assets/103026808/473b4146-3903-48a8-a3a2-4e481d411acc)

This can either be year, transport mode or themes weighting. I hope the first two are self explanatory.

Each theme is assigned to a theme category. So when you move one of the theme category you require that atleast one theme from that cateogry is in that range. However if you press the expand button you can force it to only show rpeorts that the theme is in the specific given range.

## Summarising

Firstly each report has alot of associated text that is generated by the engine. Anything in blue is a link and will open up a text box with either reasoning for the number or further explanation.

Secondly to get an understanding of all of the results you can either export the reuslts to a csv for your own analysis. Alternatively you can press the "Download Summary PDF". On pressing this button it will take a couple of minutes to think about it. However when it returns you will have a summary rpeort pdf which will give a basic summary of the returned reports.

