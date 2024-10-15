:information_source: Rather than explaining the depths of how each module works I have given just a broad outline. I can answer questions you have.
***

# Architecture

The project is separated into the viewer and the engine. The viewer usses both some of the source code from the engine but mainly interacts through the engine output.

To understand the complete structure of the project you can see this diagram below

```mermaid
graph LR
subgraph Engine
	A[gather]
	B[extract]
	C[analyze]
end

subgraph external AI APIs
	D[chat]
	E[embedding]
end

subgraph Viewer
	F[Flask web app]
end

subgraph Internet
	G[Agencies websites]
	H[Misc Datasets]
end

subgraph Private cloud data storage
	I[Reports]
	J[Extracted datasets]
	L[Metadata]
	K[Vector database]
end

%% gather
I -->|Already scrapped reports| A
G -->|Accident Report PDFs| A
H -->|Misc datasets| A
A -->|Accident Report Text| I
A -->|Misc datasets| L

%% extract
I -->|Accident Report Text| B
B -->|Safety issues| J
B -->|Recommendations| J
B -->|Report sections| J
B <--> D

%% analyze
J -->|Safety issues and recommendations| C
C -->|Embedded datasets| K
C -->|Metadata| L
C <--> D
C <--> E

%%Viewer
F <-->|Generate response to queries| D
F <-->|Embed query to do vector search| E
K --> F

```
*Note that this is not a dependency graph, it is just trying to explain the structure of the project and flow of the program*

In short it uses large language models to read accident investigation reports and then extract and infer certain features in a report. For example safety issues, recommendations. These extracted/inferred features are then embedded and used by the viewer in a RAG like architecture.