# Entity Relationship Diagram - Freelancer Platform (Chen Notation)

```mermaid
graph TB
    %% Ana Varlıklar (Entities) - Tek Çizgili Dikdörtgenler
    Users["USERS"]
    Projects["PROJECTS"]
    Bids["BIDS"]
    Messages["MESSAGES"]
    Reviews["REVIEWS"]
    Categories["CATEGORIES"]
    Transactions["TRANSACTIONS"]
    Notifications["NOTIFICATIONS"]

    %% İlişkiler (Relationships) - Tek Çizgili Elmaslar
    Creates{"CREATES"}
    Submits{"SUBMITS"}
    Receives{"RECEIVES"}
    Sends{"SENDS"}
    Contains{"CONTAINS"}
    Has{"HAS"}
    Gives{"GIVES"}
    Categorizes{"CATEGORIZES"}
    Pays{"PAYS"}
    Notifies{"NOTIFIES"}

    %% Nitelikler (Attributes) - Kompakt Ovalar
    UserID(["○ <u>UserID</u>"])
    UserName(["○ Name"])
    UserEmail(["○ Email"])
    UserRole(["○ Role"])
    UserSkills(["○ Skills"])
    UserRating(["○ Rating"])
    
    ProjectID(["○ <u>ProjectID</u>"])
    ProjectTitle(["○ Title"])
    ProjectDesc(["○ Description"])
    ProjectBudget(["○ Budget"])
    ProjectDeadline(["○ Deadline"])
    ProjectStatus(["○ Status"])
    
    BidID(["○ <u>BidID</u>"])
    BidPrice(["○ Price"])
    BidDuration(["○ Duration"])
    BidStatus(["○ Status"])
    
    MessageID(["○ <u>MessageID</u>"])
    MessageContent(["○ Content"])
    MessageDate(["○ DateSent"])
    
    ReviewID(["○ <u>ReviewID</u>"])
    ReviewRating(["○ Rating"])
    ReviewComment(["○ Comment"])
    
    CategoryID(["○ <u>CategoryID</u>"])
    CategoryName(["○ Name"])
    
    TransactionID(["○ <u>TransactionID</u>"])
    TransactionAmount(["○ Amount"])
    TransactionStatus(["○ Status"])
    
    NotificationID(["○ <u>NotificationID</u>"])
    NotificationType(["○ Type"])
    NotificationMessage(["○ Message"])

    %% Varlık-İlişki Bağlantıları
    Users ---|"1"| Creates
    Creates ---|"N"| Projects
    
    Users ---|"1"| Submits
    Submits ---|"N"| Bids
    
    Projects ---|"1"| Receives
    Receives ---|"N"| Bids
    
    Users ---|"1"| Sends
    Sends ---|"N"| Messages
    
    Projects ---|"1"| Contains
    Contains ---|"N"| Messages
    
    Projects ---|"1"| Has
    Has ---|"N"| Reviews
    
    Users ---|"1"| Gives
    Gives ---|"N"| Reviews
    
    Categories ---|"1"| Categorizes
    Categorizes ---|"N"| Projects
    
    Users ---|"1"| Pays
    Pays ---|"N"| Transactions
    
    Users ---|"1"| Notifies
    Notifies ---|"N"| Notifications

    %% Nitelik Bağlantıları - Kompakt
    Users --- UserID
    Users --- UserName
    Users --- UserEmail
    Users --- UserRole
    Users --- UserSkills
    Users --- UserRating

    Projects --- ProjectID
    Projects --- ProjectTitle
    Projects --- ProjectDesc
    Projects --- ProjectBudget
    Projects --- ProjectDeadline
    Projects --- ProjectStatus

    Bids --- BidID
    Bids --- BidPrice
    Bids --- BidDuration
    Bids --- BidStatus

    Messages --- MessageID
    Messages --- MessageContent
    Messages --- MessageDate

    Reviews --- ReviewID
    Reviews --- ReviewRating
    Reviews --- ReviewComment

    Categories --- CategoryID
    Categories --- CategoryName

    Transactions --- TransactionID
    Transactions --- TransactionAmount
    Transactions --- TransactionStatus

    Notifications --- NotificationID
    Notifications --- NotificationType
    Notifications --- NotificationMessage

    %% Styling - Chen Notation Colors
    classDef entity fill:#87ceeb,stroke:#4682b4,stroke-width:2px
    classDef relationship fill:#daa520,stroke:#b8860b,stroke-width:2px
    classDef attribute fill:#90ee90,stroke:#32cd32,stroke-width:2px

    class Users,Projects,Bids,Messages,Reviews,Categories,Transactions,Notifications entity
    class Creates,Submits,Receives,Sends,Contains,Has,Gives,Categorizes,Pays,Notifies relationship
    class UserID,UserName,UserEmail,UserRole,UserSkills,UserRating,ProjectID,ProjectTitle,ProjectDesc,ProjectBudget,ProjectDeadline,ProjectStatus,BidID,BidPrice,BidDuration,BidStatus,MessageID,MessageContent,MessageDate,ReviewID,ReviewRating,ReviewComment,CategoryID,CategoryName,TransactionID,TransactionAmount,TransactionStatus,NotificationID,NotificationType,NotificationMessage attribute
```
