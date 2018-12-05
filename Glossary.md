Glossary of technical and non-technical terms used within Baudit is noted below:

# Application Terminology
Definitions that are within the scope and usage of the Baudit application and it's specification are listed below:

#### Account
A storage of a username, password, type of account and contact information (password and email) that can be connected to a User.

#### User
A individual who is directly interacting with Baudit on their local device such as a Android phone.

*  Patient - A User who is registered to a Patient account within Baudit.

*  Care Taker - A User who is registered to a Care Provider account within Baudit.

#### Body Location Photo
A patient can upload front and back body photos to indicate where photo records were taken on their body

#### Medical Problem
A initial medical issue that a patient can create.

#### Medical Problem List
A list of the Patient's medical problem(s).

#### Medical Problem Record
A item a patient or care provider can attach onto a medical problem. They can include:
 1. Photos - User (Patient) entered.
 2. Comments - User (Patient or Care Provider) entered.
 3. Geo location - User (Patient) entered.
 4. Body Location - User (Patient) entered, matches with specified photo.
 5. Title - User (Patient) entered.

#### Medical Problem Record List
A list of a Patient's medical record(s).

* Assigned Patients List - A list of Patients assigned to a Care Provider

# Technical Terminology
Definitions within that have a direct technical nature and are independent of the Baudit application and it's specification are listed below:

#### Elasticsearch 
A open-source, RESTful, distributed search and analytics engine built on Apache Lucene

#### JUnit
A unit testing framework for Java programming language.
 
#### Model-View-Presenter (MVP)
An Android architectural pattern that derives from MVC
*  Model - Handles the data and business logic of the app. Doesn't know anything about Views. Signals Presenters when it has updated data.
*  View - A drawing of the Model data. Does not know anything about the Model. Let's the Presenter know when the View has been interacted with. The Presenter tells the View when to update and with what data.
*  Presenter - A mediator between the Model and the View. Ensures that the two can influence each other without knowing anything about each other.

#### Sqlite
A software library that provides a relational database management system

#### Singleton Pattern
Design pattern that restricts only one instantiation of a class to a single object

## Medical Terminology
Definitions within that have a direct medical nature and are independent of the Baudit application and it's specification are listed below:

#### Benign tumor
A tumor that does not metastasize or invade and destroy adjacent normal tissue.

#### Malignant tumor
A tumor characterized by uncontrolled growth; cancerous, invasive, or metastatic.

#### Melanoma
Any of several types of skin tumors characterized by the malignant growth of melanocytes.

#### Premalignant tumor
A tumor that appears to be developing properties of cancer.

# Other Terminology
Definitions that fail to meet the above definition categories are listed below:

# References 
Please look at Baudit's [Information Sources](https://github.com/CMPUT301F18T16/Baudit/wiki/Information-Sources).
