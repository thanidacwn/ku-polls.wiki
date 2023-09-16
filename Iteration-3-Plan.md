# Goal

Add user authentication and the user can vote only 1 vote per poll.

# Domain model

<img width="504" alt="Screenshot 2566-09-16 at 11 16 04" src="https://github.com/thanidacwn/ku-polls/assets/92778351/1d9b75b0-a795-4d54-b946-1de9ee8d0a63">

For my Vote models, they have  user, question and choice for my attribute. The Vote model represents an individual's vote or choice in response to a specific question. It allows users to track which user voted for which choice in a given question.
Fields:
1. user: A foreign key reference to the Django User model, representing the user who cast the vote. 
2. choice: A foreign key reference to the Choice model, indicating the option selected by the user when voting.
3. question: A foreign key reference to the Question model, specifying the question to which the vote is related. This field is nullable (null=True) to handle cases where votes might be associated with questions but not with users.

These models together provide the foundation for creating a voting system where users can cast their votes on specific questions by selecting one of the available choices. The Vote model serves as the intermediary between users, choices, and questions, allowing to track and analyze user preferences and voting patterns.


## Features

1. Users who are not authenticated cannot cast a vote. 
2. Users can modify their vote, and the new vote will take the place of the old one. 
3. Throughout the voting period, users have the option to cast another ballot. 
4. When a user chooses a poll that they have already voted in, his previous selection is displayed in the list of options. 

## Evaluation Criteria

1. A list of available polls is displayed on the polls home page (the poll questions that in the polling period). 
2. Users can choose from one of the polls that are available and cast their vote, which is correctly tallied. 
3. All navigational links are functional. 
4. Every unit test succeeds. 
5. All work is submitted to GitHub, reviewed, and committed.