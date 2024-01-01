# Glossary
<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
G.01 | Activity Feed: | It is an area customised for each user according to the users they follow. This area is designed to send notifications and inform the user when any of the other users they follow like a story or start following a user.
-- | -- | --
G.02 | User: | A user is defined as a person who registers to the application and uploads necessary personal data to the system.
G.03 | Guest: | A guest is defined as a person who connects The Dutluk App and hasn't been registered yet.
G.04 | Profile: | The section containing a user's name and surname, username, email, password change field, biography and profile photo.
G.05 | App: | The short name used in the documentation of the Dutluk application, which will be available on the web and mobile.
G.06 | Story: | A snapshot that can only be created by any app user and reflects that user's personal memory of an event. Stories have a written narrative section, a title section, a photo section, a time section and a location section or sections and have tags.
G.07 | Time Dimension | The name given in documentation to the time expression form that the user uses when uploading a story to the app. The time dimension allows the user to indicate the time of an event as a point on a timeline, or it can be expressed as a specific time interval. In addition, the unit used in the dimension of time expressed as a point or interval can be a second, minute, hour, day, season, year or decade.
G.08 | Be on session: | The state of being online in the system until a user logs out after entering the application with credentials.
G.09 | Dutluk: | Refers to the name of the application. It is divided into two as mobile and web, and when used alone, it refers to both.
G.10 | Karadut: | It is the name given to the recommendation engine used in Dutluk.
G.11 | User-taste: | It is the vector value for each user in Dutluk and is updated according to the stories the user likes. It is used by Karadut for recommendation.
G.12 | Vector expression of a story: | It is a 300-dimensional vector expression calculated by Karadut for each story with the help of the model. This expression is also used by Karadut for operations such as recommendation, user-taste update.
G.13 | Model: | It is a pre-trained word2vec model for the translation of stories into vectorial expression by Karadut.
G.14 | User-weight: | It is the value that expresses how many stories the user currently likes. It takes an integer value and is updated after each like-unlike operation. User-taste is used by Karadut in update processes.
# Preparation of Requirements
While writing the requirements, care will be taken to ensure that each requirement has the following 7 characteristics.

* Atomic: A requirement should be atomic, which means it should be concise and focused on a specific aspect of the system. This helps ensure that the requirement is clear and unambiguous.
* Complete: A requirement should be complete, meaning that all necessary information should be included in the requirement. This prevents any ambiguity and allows development teams to fully understand what's needed.
* Consistent: A requirement should be consistent with other requirements, meaning it should not contradict or duplicate other requirements.
* Testable: A requirement should be testable, meaning that it should be possible to verify that the requirement has been met through testing or other means.
* Feasible: A requirement should be feasible, meaning that it should be possible to implement the requirement within the constraints of the project.
* Well-Defined: A requirement should be well-defined, meaning that it should be specific enough to provide a clear understanding of what is expected.
* Traceable: A requirement should be traceable, meaning that it should be possible to track the requirement back to its source and to any related requirements or documentation.
# Requirements Notation




R. | X. | X. | X.
-- | -- | -- | --
Requirements | Release of Product | 1: Functional Req. | # of requirements.
  | 1,2,3 etc | 2: Non Functional Req. |
# Existing Requirements
<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

R.1.2.01 | The Dutluk platform shall be published as a web app. | General | Web
-- | -- | -- | --
R.1.2.02 | The Dutluk platform shall be published as a mobile app. | General | Mobile
R.1.2.03 | The Dutluk platform shall be avaliable both for ios and android. | General | Mobile
R.1.2.04 | The platform shall be published in English | General | Language
R.1.1.01 | The homepage shall have a sign-up feature where guestes can create an account to be a user of the platform. | General | Register
R.1.1.02 | The homepage shall have a log-in feature where users can access the app. | General | Login
R.1.1.03 | Users shall be able to sign up with their email and their password. | Login-Register-Logout | Register
R.1.1.04 | The username shall be created during registration. | Login-Register-Logout | Username
R.1.1.05 | Each username shall be unique. | Login-Register-Logout | Username
R.1.1.06 | Each mail address shall be unique. | Login-Register-Logout | Mail Address
R.1.1.07 | Users shall be able to edit their profile bio, and user photo after registering the app. | Login-Register-Logout | Personal Info
R.1.1.08 | When users register, they will be redirected to the login page. | Login-Register-Logout | Routing
R.1.1.09 | Users shall be able to login the app with their credentials. | Login-Register-Logout | Login
R.1.1.10 | Users shall be able to log out to leave the session. | Login-Register-Logout | Logout
R.1.1.11 | If a user enters the wrong email, username or password, "incorrect identifier or password" error shall be thrown. | Login-Register-Logout | Login
R.1.1.12 | A user shall not be able to enter the application a second time while in session in the system. | Login-Register-Logout | User
R.1.1.13 | Stories shall be created only and only by the app users. | Create Story | User
R.1.1.14 | Each user shall be able to create any number of stories. | Create Story | Quote
R.1.1.15 | Only users with "be on session" can create a story. | Create Story | User
R.1.1.16 | When creating a story to the app, the title of the story shall be requested from the user. | Create Story | Title
R.1.1.17 | When creating a story to the app, the text content of the story shall be requested from the user. | Create Story | Text Content
R.1.1.18 | When creating a story to the app, the image(s) of the story shall be requested from the user. | Create Story | Image
R.1.1.19 | When creating a story to the app, the location(s) of the story shall be requested from the user. | Create Story | Location
R.1.1.20 | When creating a story for the app, the time type of the story shall be determined by the user. | Create Story | Time Resolution
R.1.1.21 | The time dimension shall be able to point to an exact time on the timeline. | Create Story | Time Resolution
R.1.1.22 | The time dimension shall point to an interval on the timeline. | Create Story | Time Resolution
R.1.1.23 | The time dimension shall be specified as a specific moment. | Create Story | Time Resolution
R.1.1.24 | The time dimension shall be a specific day. | Create Story | Time Resolution
R.1.1.25 | The time dimension shall be able to be specified as a specific season of a specific year. | Create Story | Time Resolution
R.1.1.26 | The time dimension shall be able to be specified as a specific year. | Create Story | Time Resolution
R.1.1.27 | The time dimension shall be able to be specified as a specific decade. | Create Story | Time Resolution
R.1.1.28 | Users shall be able to give location information to the stories they will create. | Create Story | Location
R.1.1.29 | Users shall be able to assign tags to the stories they create. | Create Story | Tags
R.1.1.30 | In cases where there is more than one tag, the app shall be suitable for entering more than one tag. | Create Story | Tags
R.1.1.31 | In cases where there is more than one location information, the app shall be suitable for entering more than one location information. | Create Story | Location
R.1.1.32 | All story posts shall be owned by only and only one user. | Story Piece | User
R.1.1.33 | All story posts shall have only and only one title. | Story Piece | Title
R.1.1.34 | All story posts shall have a text content (any length). location, and date information | Story Piece | Text Content
R.1.1.35 | All story posts shall have at least one location (multiple locations allowed). | Story Piece | Location
R.1.1.36 | All story posts shall have and date or date-time information according to the user time type preferences. | Story Piece | Time Resolution
R.1.1.37 | The user shall be able to unfollow the users they have followed | Story Piece | Unfollow
R.1.1.38 | The user shall be able to follow other users | Story Piece | Follow
R.1.1.39 | Users shall be able to like other users’ stories | Story Piece | Like
R.1.1.40 | Users shall be able to comment on the stories created and published on the app. | Story Piece | Comment
R.1.1.41 | Users and guests shall be able to search for a specific keyword on the app page. | Story Piece | Search
R.1.1.42 | There shall be an “add story” feature on a user’s page. | Story Piece | Create
R.1.1.43 | There shall be a delete feature where a user can delete his/her specific story. | Story Piece | Delete
R.1.1.44 | There shall be an edit feature to edit a user’s specific story. | Story Piece | Edit
R.1.1.45 | A user shall be able to delete a story that belongs to him/her and only him/her. | Story Piece | Delete
R.1.1.46 | A user must be able to edit a story that belongs to him/her and only him/her. | Story Piece | Edit
R.1.1.47 | Only users with "be on session" can comment on a story. | Story Piece | Comment
R.1.1.48 | Only users with "be on session" can like a story. | Story Piece | Like
R.1.1.49 | The user shall only be able to delete comments that he or she has created. | Story Piece | Comment
R.1.1.50 | The users shall be able to upload their profile picture. | Profile | Picture
R.1.1.51 | The users shall be able to add personel info on their profile. | Profile | Personel Info
R.1.1.52 | The app shall have the ability to select a specific location and search for stories that take place in that location. | Search | Location
R.1.1.53 | The app shall have the feature of selecting a location as the centre, then specifying an area by entering radius information and filtering the stories in this area. | Search | Location
R.1.1.54 | There shall be a feature to search for stories that take place before or after a certain date. | Search | Date
R.1.1.55 | There shall be a feature to search for stories that take place before or after a certain date-time. | Search | Date-Time
# New Requirements
<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
R.2.1.01 | Each user should be able to see in their activity feed when a user in their follow list likes a story and who liked it. | Activity Feed | -
-- | -- | -- | --
R.2.1.02 | Users should be able to see the stories that take place in a location in chronological order on a single screen. | Search | Location
R.2.1.03 | Users should be able to increase or decrease the story selection areas by adding distance information when searching based on location. | Search | Location
R.2.1.04 | Users should be able to add a date-time filter to the stories they filter by searching based on location and distance. | Search | Time
R.2.1.05 | Each user should be able to see in their recommended feed the stories related to the followed users' stories labels, locations, dates. | Recommendation | -
R.2.1.06 | The recommendation engine (Karadut) model shall be designed to use the word2vec method. | Recommendation | Model
R.2.1.07 | The recommendation engine (Karadut) shall be able to semantically evaluate the title, body and tags entered by the user while creating stories. | Recommendation | Semantic Word
R.2.1.08 | The desired weights shall be given to the text and title parts, which are semantically evaluated in the recommendation engine (Karadut). | Recommendation | Weight
R.2.1.09 | For each story created in Dutluk, the vector expression of that story shall be calculated with the help of the model. | Recommendation | -
R.2.1.10 | When at least one of the title, text, tags values of a story is changed, the vector value of the story shall be recalculated. | Recommendation | Update
R.2.1.11 | Vector values calculated with the help of the model for each story in Dutluk shall be recorded in the database. | Recommendation | Database
R.2.1.12 | The vector expression of each story shall have the same id as the id of the story. | Recommendation | Id
R.2.1.13 | When a user who has never liked a story before likes one of the stories in Dutluk, the equivalent of the vector expression of the story he/she likes shall be defined to that user as user-taste. | Recommendation | User-taste
R.2.1.14 | When a user who has already liked a story in Dutluk likes another story, the user-taste of that user shall be updated according to the vector of the story. | Recommendation | User-taste
R.2.1.15 | When a user who has previously liked a story in Dutluk unlikes a story, the user-taste of that user shall be updated according to the story's vector. | Recommendation | User-taste
R.2.1.16 | In user-taste update processes, the number of stories that the user has liked so far should be taken into account and this value shall be expressed as user-weight. | Recommendation | Like
R.2.1.17 | In user-taste update processes, the user-weight value shall be taken into account in the process between the vector of the favourite story and the ready user-taste vector. | Recommendation | Like
R.2.1.18 | When the user's user-weight is 0, all values in the user-taste vector shall be reset to zero. | Recommendation | User-taste
R.2.1.19 | The user-taste vector shall be updated after each like and unlike operation. | Recommendation | Update
R.2.1.20 | There shall be a user-taste vector for each user and this vector must have the same id as the user id. | Recommendation | User-taste
R.2.1.21 | The recommendation engine (Karadut) should be able to calculate the similarities between the vectors of the stories. | Recommendation | Similarity
R.2.1.22 | Recommendation engine (Karadut) shall be able to calculate the similarities of user-taste vectors. | Recommendation | Similarity
R.2.1.23 | Recommendation engine (Karadut) shall be able to calculate the similarities between user-taste vectors and story vectors. | Recommendation | Similarity
R.2.1.24 | The Recommendation Engine (Karadut) shall suggest stories based on the similarities between user-taste and story vectors. | Recommendation | Similarity
R.2.1.25 | Users shall be advised on the calculated similarity between their user-taste and the user-taste of other users. | Recommendation | -
R.2.1.26 | Users shall be recommended stories based on the calculated similarities between their user-taste and the vector values of the stories. | Recommendation | -
R.2.1.27 | The stories recommended to users shall not include stories that they have previously liked. | Recommendation | Excluded Suggestions
R.2.1.28 | Among the accounts recommended to users for follow-up, the accounts they follow shall not be included. | Recommendation | Excluded Suggestions
R.2.1.29 | When a story is deleted from the Dutluk, the vector value of that story shall also be deleted from the Recommendation Engine. | Recommendation | Delete Story
R.2.2.30 | The recommendation engine (Karadut) shall also be designed to process incoming requests in order. | Recommendation | Robustness
R.2.2.31 | The recommendation engine(Karadut) shall be designed to queue incoming requests when any endpoint is busy. | Recommendation | Robustness
R.2.2.32 | While designing and developing the Recommendation Engine (Karadut), care shall be taken to ensure that it has a modular structure. | Recommendation | Maintainbility, Configurability
R.2.2.33 | In Recommendation Engine (Karadut), similar tasks shall be collected under a function and code complexity will be avoided. | Recommendation | Flexibility , Usability
R.2.2.34 | Functions written in the Recommendation Engine (Karadut) shall have a description section to increase redability. | Recommendation | Documentation
R.2.2.35 | In order to localise possible errors in the Recommendation Engine (Karadut), log mechanisms shall be installed in the functions and modules in order to trace where the error came from. | Recommendation | Traceability
R.2.2.36 | The db reset endpoint in the Recommendation Engine(Karadut) shall be password protected. | Recommendation | Securability
R.2.2.37 | Unit test shall be done for login page. | Unit Test | Test
R.2.2.38 | Unit test shall be done for register page. | Unit Test | Test
R.2.2.39 | Unit test shall be done for all stories page. | Unit Test | Test
R.2.2.40 | Unit test shall be done for profile page. | Unit Test | Test
R.2.2.41 | Unit test shall be done for followed user stories page. | Unit Test | Test
R.2.2.42 | Unit test shall be done for recommended page. | Unit Test | Test
R.2.2.43 | Unit test shall be done for story detail page. | Unit Test | Test
R.2.2.44 | Unit test shall be done for story search page. | Unit Test | Test
R.2.2.45 | Unit test shall be done for time line search page. | Unit Test | Test

 

