Welcome to the spotifyDEML wiki!

**Architecture **

![Architecture](https://github.com/JC-B/spotifyDEML/blob/master/Architecture%20Diagram.jpg)


**Entity Relationship**
![ER](https://github.com/JC-B/spotifyDEML/blob/master/DatabaseDiagram.jpeg)


# Low latency reads and updates:

OK
Batch processing for insights

BAD
Lacking in streaming capacity

# Scalability:
GOOD
Started at 12 hours. Performs at 15 mins

OK
Parallel processing
2 GB of data gathered in every run 

BAD
Unsure about Music snippets

# Generalization:

# Extensibility:
GOOD
Structured well

OK
Add new calls fairly in a template

BAD
Need AIRFLOW or JENKINS in there

# Ad hoc queries:

# Minimal maintenance:
OK
Fairly script based deployment

# Debuggability:
OK
Error logging

NEED TO
Inform on error and differentiate error levels

#Future development
ML 👍
Snippet processing to predict genre

Recommendation and health

Development fixes

