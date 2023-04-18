
### Health_classification()
This function takes in a claim made by a user as a parameter. The claim is cleaned of any spaces or non-alphanumeric symbols and then fed into the prediction model in order to retrieve a true or false verdict.

### Create_query()
This function takes in three parameter inputs. One for the query text, one for the response, and one for the verdict. The three inputs are stored in an instance of a query model where it is returned and stored in the system’s database.

### remove_query()
This function takes in an id as a parameter. It searches the database for the query that matches that id, then it proceeds to delete that query from the system’s database.
