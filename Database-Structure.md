## Introduction
This page describes the various types of documents, and the general structure of the newest [version](https://github.com/Saharco/YP1-Vedibarta/wiki/Database-Versioning) of our database. The database itself can be found at <https://console.firebase.google.com/project/vedibarta-83bcf/database/firestore/data~2F>.  

## General Structure
These are the the various types of documents that can be found in our system:  
* [Student](https://github.com/Saharco/YP1-Vedibarta/wiki/Database-Structure#student)
* [Teacher](https://github.com/Saharco/YP1-Vedibarta/wiki/Database-Structure#teacher)
* [Chat](https://github.com/Saharco/YP1-Vedibarta/wiki/Database-Structure#chat)
* [Class](https://github.com/Saharco/YP1-Vedibarta/wiki/Database-Structure#class)
* [AbuseReport](https://github.com/Saharco/YP1-Vedibarta/wiki/Database-Structure#abuse-report)

All documents of a specific type can be found under the document of the wanted version, in their own collection. The general structure of the database looks like so:
```
<collection>
 development
     |     <document>
     | - - - 1.0.0
     |         |          . . .
     | - - - 1.0.1
     |         |          . . .
     | - - - 1.0.2
     |         |       <collection>
     |         | - - -   students
     |         | - - -   teachers
     |         | - - -    chats
     |         | - - -   classes
     |         | - - - abuseReports
 production
     |       . . .
   tests
     |       . . .
```

## Document Types
Following is a full description of each document-type:  
### Student
A student document contains the following fields:
* uid:              String (an authentication token)
* name:             String
* gender:           String (one of: "MALE", "FEMALE", "NONE")
* photo:            String (a URL reference)
* grade:            String (one of: "TENTH", "ELEVENTH", "TWELFTH")
* region:           String
* school:           String
* characteristics:  Map<String, Boolean>
* hobbies:          Array\<String\>

> **Note:** the reason the characteristics field is of type Map<String, Boolean> is so that we could filter students based on the existence of any characteristic. It also allows us to change the supported characteristics list dynamically.  

### Teacher
A teacher document contains the following fields:
* uid:                    String (an authentication token)
* name:                   String
* gender:                 String (one of: "MALE", "FEMALE", "NONE")
* photo:                  String (a URL reference)
* grades:                 Map<String, Boolean>
* regions:                Array\<String\>
* schools:                Array\<String\>
* schoolCharacteristics:  Map<String, Boolean>
* teachingSubjects:       Map<String, Boolean>
* timetable:              Map<String, Boolean> (keys in the format: "\<WEEKDAY\>$\<HOUR\>")

> **Note:** the reason the grades, schoolCharacteristics, teachingSubjects and timetable fields are of type Map<String, Boolean> is so that we could filter teachers based on the existence of any specific value. It also allows us to change the supported grades/characteristics/subjects lists dynamically.  

### Chat
A chat document contains the following fields:  
* chat: String (The id of the chat)
* lastMessage:           String
* lastMessageTimestamp:  Timestamp
* numMessages:           Int
* participantsId:        Array\<String\>
* participantsName:      Array\<String\>

Additionally, every chat document contains a collection of messages

> **Note:** The fields lastMessage, lastMessageTimestamp, numMessages and participantsName are redundant since their info could be retrieved by reading the messages collection or the participant's documents. Their purpose is to reduce the amount of document reads.

#### Message
A message document contains the following fields:  
* receiver:   String (the uid of the receiver)
* sender:     String (the uid of the sender, or "-1" if that's a system message)
* text:       String
* timestamp:  Timestamp

### Class
A class document contains the following fields:  
* name:         String
* description:  String
* photo:        String (a URL reference)
* teacherID:    String
* studentsIDs:  Array\<String\>

### Abuse-Report
An abuse-report document contains the following fields:  
* abuserId:      String
* abuserName:    String
* abuserPhoto:   String (a URL reference)
* abuserGender:  String (one of: "MALE", "FEMALE", "NONE")
* senderId:      String
* senderName:    String
* senderPhoto:   String (a URL reference)
* senderGender:  String (one of: "MALE", "FEMALE", "NONE")
* content:       String
* receiverId:    String
* time:          Timestamp
> **Note:** The fields abuserName, abuserPhoto, abuserGender, senderName, senderPhoto and senderGender are redundant since their info could be retrieved by reading the user's documents. Their purpose is to reduce the amount of document reads.
