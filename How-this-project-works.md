:information_source: Rather than explaining the depths of how each module works I have given just a broad outline. More information can be found out by
1. reading the source code
2. reading the final report for the Proof of Concept, [found here](https://github.com/1jamesthompson1/TAIC-report-summary/blob/3316e1f6d33a4af41abc5aff882f3793d6b47ae4/Project%20documents/Uni%20documents/Final%20Report/21011195_159333_Final_Report.pdf)


***


# Tools

The engine is exclusively made using python. With the LLM of choice being gpt 3.5 and gpt 4.0 from openAI.
The webapp is slightly different and uses python's flask along with JS to make it work smoothly.

# Architecture

The project is seperated into the viewer and the engine. The viewer is used to interact with the output from the engine and perform some second order analysis/summarising.

To understand the complete structure of the project you can see this diagram below

~~~mermaid
graph LR
subgraph Python
	subgraph Engine
		A[Gather and Wrangle]
		B[Extract and Analyze]
		F[Verify]
	end

	subgraph openAI API
		D[ChatCompletion]
	end

	subgraph Viewer
		E[Flask web app]
	end
end

subgraph Output Folder
	H[Reports]
	I[Themes and Weightings for each report and global]
end



G[Validation set]

subgraph R/Rmd
	C[Report Making]
end


B -->|prompts and report text| D -->|responses| B
A -->|Report PDFs and Text extraction| H
B -->|Weightings and theme summaries| I
H --> B
I --> F
H --> E
I --> E
I --> C
G --> |validation| F
F -->|prompt| D -->|responses| F
~~~
*Note that this is not a dependency graph, it is just trying to explain the strucutre of the project and flow of the program*