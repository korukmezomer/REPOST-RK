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

    %% Nitelikler (Attributes) - Ultra Kompakt Ovalar
    UserID(["○ <u>UserID</u>"])
    UserName(["○ Name"])
    UserEmail(["○ Email"])
    
    ProjectID(["○ <u>ProjectID</u>"])
    ProjectTitle(["○ Title"])
    ProjectBudget(["○ Budget"])
    
    BidID(["○ <u>BidID</u>"])
    BidPrice(["○ Price"])
    BidStatus(["○ Status"])
    
    MessageID(["○ <u>MessageID</u>"])
    MessageContent(["○ Content"])
    
    ReviewID(["○ <u>ReviewID</u>"])
    ReviewRating(["○ Rating"])
    
    CategoryID(["○ <u>CategoryID</u>"])
    CategoryName(["○ Name"])
    
    TransactionID(["○ <u>TransactionID</u>"])
    TransactionAmount(["○ Amount"])
    
    NotificationID(["○ <u>NotificationID</u>"])
    NotificationType(["○ Type"])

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

    %% Nitelik Bağlantıları - Ultra Kompakt
    Users --- UserID
    Users --- UserName
    Users --- UserEmail

    Projects --- ProjectID
    Projects --- ProjectTitle
    Projects --- ProjectBudget

    Bids --- BidID
    Bids --- BidPrice
    Bids --- BidStatus

    Messages --- MessageID
    Messages --- MessageContent

    Reviews --- ReviewID
    Reviews --- ReviewRating

    Categories --- CategoryID
    Categories --- CategoryName

    Transactions --- TransactionID
    Transactions --- TransactionAmount

    Notifications --- NotificationID
    Notifications --- NotificationType

    %% Styling - Chen Notation Colors
    classDef entity fill:#87ceeb,stroke:#4682b4,stroke-width:2px
    classDef relationship fill:#daa520,stroke:#b8860b,stroke-width:2px
    classDef attribute fill:#90ee90,stroke:#32cd32,stroke-width:2px

    class Users,Projects,Bids,Messages,Reviews,Categories,Transactions,Notifications entity
    class Creates,Submits,Receives,Sends,Contains,Has,Gives,Categorizes,Pays,Notifies relationship
    class UserID,UserName,UserEmail,ProjectID,ProjectTitle,ProjectBudget,BidID,BidPrice,BidStatus,MessageID,MessageContent,ReviewID,ReviewRating,CategoryID,CategoryName,TransactionID,TransactionAmount,NotificationID,NotificationType attribute
```
