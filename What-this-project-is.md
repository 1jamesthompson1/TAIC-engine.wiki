The project is split into two sub projects.

These are the engine and the viewer.


## Engine

The engine is a command line application that will do three things.
1. Scrape and download all of the published it can find from agency's public website
2. Extract/Infer safety issues, recommendations etc from each report
3. Prepare and upload datasets to the viewer to keep it up to date.

Uses external services from [openAI](https://openai.com/), [voyageai](https://voyageai.com/) and [anthropic](https://anthropic.com/). These are simply used to get access to the best LLMs and embedding models.

You can find out how to run it locally [here](How-to-use-this-project.md#engine)

## Viewer

The viewer is a web application that provides a user interface to the engine output. Namely it implements a search that allows for semantic searching of all agencies documents.

Its intended to be a tool for both investigators and researchers. Allowing investigators to find relevant reports and sections when needed and researchers to more easily study the broad strokes of the data.

This viewer is deployed privately for use by TAIC. However this project is open so you can run the engine yourself and then either run the viewer locally or host it. I am happy to help if you have any questions or need help getting it setup.