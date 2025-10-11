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
    UserPassword(["○ Password"])
    UserRole(["○ Role"])
    UserBio(["○ Bio"])
    UserSkills(["○ Skills"])
    UserRating(["○ Rating"])
    UserLocation(["○ Location"])
    UserVerified(["○ Verified"])
    
    ProjectID(["○ <u>ProjectID</u>"])
    ProjectTitle(["○ Title"])
    ProjectDesc(["○ Description"])
    ProjectBudgetMin(["○ BudgetMin"])
    ProjectBudgetMax(["○ BudgetMax"])
    ProjectDeadline(["○ Deadline"])
    ProjectStatus(["○ Status"])
    ProjectAttachment(["○ Attachment"])
    ProjectViews(["○ Views"])
    
    BidID(["○ <u>BidID</u>"])
    BidPrice(["○ Price"])
    BidDuration(["○ Duration"])
    BidCoverLetter(["○ CoverLetter"])
    BidStatus(["○ Status"])
    
    MessageID(["○ <u>MessageID</u>"])
    MessageContent(["○ Content"])
    MessageDateSent(["○ DateSent"])
    MessageIsRead(["○ IsRead"])
    
    ReviewID(["○ <u>ReviewID</u>"])
    ReviewRating(["○ Rating"])
    ReviewComment(["○ Comment"])
    ReviewDateGiven(["○ DateGiven"])
    
    CategoryID(["○ <u>CategoryID</u>"])
    CategoryName(["○ Name"])
    CategoryDesc(["○ Description"])
    
    TransactionID(["○ <u>TransactionID</u>"])
    TransactionAmount(["○ Amount"])
    TransactionStatus(["○ Status"])
    TransactionPaymentDate(["○ PaymentDate"])
    
    NotificationID(["○ <u>NotificationID</u>"])
    NotificationType(["○ Type"])
    NotificationMessage(["○ Message"])
    NotificationIsRead(["○ IsRead"])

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
    Users --- UserPassword
    Users --- UserRole
    Users --- UserBio
    Users --- UserSkills
    Users --- UserRating
    Users --- UserLocation
    Users --- UserVerified

    Projects --- ProjectID
    Projects --- ProjectTitle
    Projects --- ProjectDesc
    Projects --- ProjectBudgetMin
    Projects --- ProjectBudgetMax
    Projects --- ProjectDeadline
    Projects --- ProjectStatus
    Projects --- ProjectAttachment
    Projects --- ProjectViews

    Bids --- BidID
    Bids --- BidPrice
    Bids --- BidDuration
    Bids --- BidCoverLetter
    Bids --- BidStatus

    Messages --- MessageID
    Messages --- MessageContent
    Messages --- MessageDateSent
    Messages --- MessageIsRead

    Reviews --- ReviewID
    Reviews --- ReviewRating
    Reviews --- ReviewComment
    Reviews --- ReviewDateGiven

    Categories --- CategoryID
    Categories --- CategoryName
    Categories --- CategoryDesc

    Transactions --- TransactionID
    Transactions --- TransactionAmount
    Transactions --- TransactionStatus
    Transactions --- TransactionPaymentDate

    Notifications --- NotificationID
    Notifications --- NotificationType
    Notifications --- NotificationMessage
    Notifications --- NotificationIsRead

    %% Styling - Chen Notation Colors
    classDef entity fill:#87ceeb,stroke:#4682b4,stroke-width:2px
    classDef relationship fill:#daa520,stroke:#b8860b,stroke-width:2px
    classDef attribute fill:#90ee90,stroke:#32cd32,stroke-width:2px

    class Users,Projects,Bids,Messages,Reviews,Categories,Transactions,Notifications entity
    class Creates,Submits,Receives,Sends,Contains,Has,Gives,Categorizes,Pays,Notifies relationship
    class UserID,UserName,UserEmail,UserPassword,UserRole,UserBio,UserSkills,UserRating,UserLocation,UserVerified,ProjectID,ProjectTitle,ProjectDesc,ProjectBudgetMin,ProjectBudgetMax,ProjectDeadline,ProjectStatus,ProjectAttachment,ProjectViews,BidID,BidPrice,BidDuration,BidCoverLetter,BidStatus,MessageID,MessageContent,MessageDateSent,MessageIsRead,ReviewID,ReviewRating,ReviewComment,ReviewDateGiven,CategoryID,CategoryName,CategoryDesc,TransactionID,TransactionAmount,TransactionStatus,TransactionPaymentDate,NotificationID,NotificationType,NotificationMessage,NotificationIsRead attribute
```
