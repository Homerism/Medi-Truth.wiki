### Create_reaction()
This function takes in three parameters, one for the doctor’s id, one for the rating(approve/disapprove), and one for the article’s id. The article is called by the function and the rating as well as the doctor’s id is appended to the article and stored within the system’s database.

### article_search()
This function takes in a keyword as a parameter and filters articles based on that keyword. This is used when displaying articles for users of the system.

### Calculate_rating()
This function takes in an article’s id and it uses that id to count the number of approves and disapproves that article has. It then tallies up both to get the total number of ratings. Finally, it takes the approved ratings and divides that figure by the total number of ratings, and multiplies that percent by 100 in order to get the final percentage rating of the article.
