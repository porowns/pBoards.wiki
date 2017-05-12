# Models 

These are models that will be represented in this application, in simple terms. These are here for my personal reference, or if you are a beginner with Python and find the models.py hard to read.

**User** {

&nbsp; &nbsp; &nbsp; &nbsp; username : String

&nbsp; &nbsp; &nbsp; &nbsp; password : String(hashed)

&nbsp; &nbsp; &nbsp; &nbsp; pinned_boards : List of Pinned Boards || Expanded by Profile Object

&nbsp; &nbsp; &nbsp; &nbsp; friends : List of Marked Users || Expanded by Profile Object

&nbsp; &nbsp; &nbsp; &nbsp; enemies : List of Marked Users || Expanded by Profile Object

};

**Board** {

&nbsp; &nbsp; &nbsp; &nbsp; name : String

&nbsp; &nbsp; &nbsp; &nbsp; category : Category Object

&nbsp; &nbsp; &nbsp; &nbsp; moderators : List of Marked Users

&nbsp; &nbsp; &nbsp; &nbsp; posts : Posts filtered by Category

};

**Post** {

&nbsp; &nbsp; &nbsp; &nbsp; title : String

&nbsp; &nbsp; &nbsp; &nbsp; body : String

&nbsp; &nbsp; &nbsp; &nbsp; category : Category Object

&nbsp; &nbsp; &nbsp; &nbsp; author : User Object

};

**Profile** {

&nbsp; &nbsp; &nbsp; &nbsp; userid : Link to User Object

&nbsp; &nbsp; &nbsp; &nbsp; pinned_boards : List of Boards

&nbsp; &nbsp; &nbsp; &nbsp; friends : List of Marked Users

&nbsp; &nbsp; &nbsp; &nbsp; enemies : List of Marked Users

};