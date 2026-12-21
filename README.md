# Calamity

A report of a flooded road and a request for drinking water can mention the same flood. Can a classifier tell what kind of help, if any, each post is asking for?

Calamity is a University of Glasgow honours project on classifying social media posts during emergencies. It uses the TREC Incident Streams datasets to study that question.

![Java and Akka extract features from posts. A Play API passes them to Python notebooks for classification and evaluation.](data/screenshots/pipeline.png)

## Follow a post through the code

1. [FileAnalysisActor](src/play-api/app/actors/FileAnalysisActor.java) and [LineProcessor](src/play-api/app/actors/LineProcessor.java) process the input. The Java code combines word embeddings, sentiment and [numeric features](src/play-api/app/features/NumericTweetFeatures.java).
2. The [Play routes](src/play-api/conf/routes) connect the notebook to the [controller](src/play-api/app/controllers/HomeController.java). See the [API notebook](src/jupyter/1-notebooks/API.ipynb) for the client side.
3. The [evaluation notebook](src/jupyter/1-notebooks/0_Test.ipynb) scores a run and compares results. The [original pipeline diagram](data/screenshots/pipeline.png) shows how the two parts fit together.

## Running the original project

This is a historical research project. The [sbt build](src/play-api/build.sbt) requires Java 8. The [launch script](src/play-api/run.sh) and [original setup script](docs/install.sh) show the expected input paths and memory settings. Check both before running the project on a modern machine.

## Credits

TREC Incident Streams supplied the datasets and evaluation scripts. The project also draws on ARK TweetNLP, Keyword Extraction in Java, GloVe, java-text-embedding and Igel.

## License

Distributed under the MIT License.
