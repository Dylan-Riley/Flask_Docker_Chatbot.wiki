> Document your model development in a Jupyter notebook that includes sections for:
>  * Business problem definition
>  * Data ingestion
>  * Exploratory data analysis,
>  * Data cleanup
>  * Model training
>  * Model evaluation

Our business model ended up with a two-pronged approach. In this github you will find a fairly simple chatbot using tensorflow to try and identify the "label" intent that best matches the user input as a proof of concept for putting a chatbot in a Flask service running in a Docker image, in [the linked](https://github.com/alasali1/shoestorechatbot) github then is our more sophisticated chatbot using the RASA framework to then offer a much more real-world chatbot for users to order shoes from a fictitious shoe store.

Both of the chatbots use a pre-defined intents and labels system, for example this one uses `intents - Copy.json` (This went through a few revisions, there is a folder "old intents" which includes past versions the bot was trained on) in which can be seen the labels we are attempting to find, and patterns to match against to help guess what the intent of the user message is. There wasn't much need for exploratory data analysis as I wrote most of the characters in that json file myself.

The data is then cleaned by splitting all of the patterns up into individual, tokenized words and lemmatizing the set, this happens in `train.py` Afterwards, the words are compiled into a bag of words for training. As a side note user chat input is also tokenized and lemmatized before comparing against the model.

This model is a pretty standard multi-level tensorflow setup, with two layers of 128 and then 64 neurons before a layer of neurons assigned to each label. There is also some dropout incorporated to aid in overfitting (as much as it can with this little data at least) and using an SGD optimizer.

Looking at the model output in the command line the last dozen epochs do show a very low loss and nearing 100% accuracy which is really leading me to believe it's overfitting to the training data. From my experimentation though this kind of bot creation and training -- as in with the manually defined intents json file -- is rather prone to overfitting. If a chat message is wildly different from what it's expecting it will ultimately be more up to random chance which intent and response it picks than intelligence. This whole write-up would be a lot more interesting with a text generation chatbot as that would include significantly more data wrangling and then have some potentially hilarious chat responses, but that ended up outside the scope of our project.