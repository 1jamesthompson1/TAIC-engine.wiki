
This program and project will have two distinct users.  
- The first will only want ot use the webapp. If you are this person then go [here](#webapp-user-instructions) for a basic guide on using the webapp.

- The second will be interested in running the program locally and running the engine for themselves. You should read the [technical instructions](#technical-instructions).

# Technical instructions

There are two distinct parts to this program and so running them are distinct operations. See more about the structure of the program [here](How-this-project-works#architecture) which I would recommend to atleast skim over.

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

## engine

### Setup engine
You need to create an `.env` file. In it you need to put:
- `OPENAI_API_KEY`
- `VOYAGE_API_KEY`
- `ANTHROPIC_API_KEY`
- `AZURE_STORAGE_ACOUNT_NAME`
- `AZURE_STORAGE_ACOUNT_KEY`

A complete run through can be done by running the following command:
```
poetry run engine -t all
```

The engine is split into multiple sections. For information about these steps please run `poetry run engine --help`. 

Note that in the cli you can only tell the engine what to do not how to do it. All the configuration can be found in the [config file](#configuration).

## viewer

The viewer is a bit different. The live viewer is run in a private Azure App service. However you can run it locally you just need to setup a few things.

### Setup local viewer

#### Run engine
As the viewer uses the engine you will need to run the complete engine script.

#### Setup env
There are a few keys that you need to add to your .env file.

These are
**App login information**
Setup a azure app registration. You need to end up with these
- CLIENT_ID
- CLIENT_SECRET
- AUTHORITY

**Account storage information**
**DB_uri** This is the address your app will use to find the lancedb vector database.

#### Running the viewer locally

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

So you will need to either click on or copy the url into your browser. In this case it would be `http://127.0.0.1:8000`.


# Webapp user instructions

The webapp will open up to a login screen. You will need to login with your microsoft account.

## Searching 

Searching can be done using the search box, just type your query and press enter or click on the 'search' button.

This will search the documents for matches to your semantic search query.

### Text search

If you just want to do a text search you can sourround it with quotes.

```
"your query"
```

If you want to search for an exact match only use two sets of double quotes

```
""your exact query""
```

## Filtering

You can apply filters to your search by pressing search settings. All filters should be self explanatory except for relevance cutoff.

**Relevance cutoff**  
When you make a search each returned item has a relevance. On top of this it will have a relevance score. To make the response to your question more accurate you can move this slider to only include the items that are actually relevant. Note that it is very sensitive.

## Search results

The results are split into three parts.

### Summary
If was a query then you will find a paragraph or so answer that will try to answer and summarize the results for you.

### Stats
By pressing on "Toggle summary info" it will open up some stats to help you understand the relevant items that it found.

### Items
Each search query will return the relevant item it found. This is what the stats and summary are based off. Remember you can tweak what counts as relevant in the search settings.