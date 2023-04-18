## Article Controller

### Most_common_words()
This function takes in a paragraph and scans it for the most frequent words or phrases used. It then adds those words or phrases to a list and returns that list.

### Get_news_articles()
This function takes in a user’s input and uses the most_common_words() to retrieve the five most frequently used words. It then sends those words to a news api so it can retrieve the most relevant news articles based on those specific key words. Finally, it appends the twenty of the most recent articles to a list and returns that list.

### Similar_claim()
This function takes in a claim and sends that claim into a google api to retrieve similar questions asked and answered.

### create_article()
This function takes in two parameters, one for a list of json article data and another for a query id. It then pulls the needed information from each of the json article data and saves that information into the app’s database.

