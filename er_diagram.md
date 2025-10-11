# Entity Relationship Diagram - Freelancer Platform (Crow's Foot Notation)

```mermaid
erDiagram
    Users {
        Long id PK
        String name
        String email
        String password
        String role
        String bio
        String skills
        Double ratingAverage
        Integer totalReviews
        String location
        Boolean isVerified
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        DateTime deletedAt
    }

    Projects {
        Long id PK
        String title
        String description
        Double budgetMin
        Double budgetMax
        DateTime deadline
        String status
        String attachment
        Integer views
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        DateTime deletedAt
    }

    Bids {
        Long id PK
        Double price
        Integer durationDays
        String coverLetter
        String status
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        DateTime deletedAt
    }

    Messages {
        Long id PK
        String content
        DateTime dateSent
        Boolean isRead
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        DateTime deletedAt
    }

    Reviews {
        Long id PK
        Integer rating
        String comment
        DateTime dateGiven
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        DateTime deletedAt
    }

    Categories {
        Long id PK
        String name
        String description
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        DateTime deletedAt
    }

    Transactions {
        Long id PK
        Double amount
        String status
        DateTime paymentDate
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        DateTime deletedAt
    }

    Notifications {
        Long id PK
        String type
        String message
        Boolean isRead
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        DateTime deletedAt
    }

    %% İlişki Varlıkları (Associative Entities)
    User_Project {
        Long userId FK
        Long projectId FK
        String role
        DateTime assignedAt
    }

    Project_Bid {
        Long projectId FK
        Long bidId FK
        DateTime submittedAt
    }

    User_Message {
        Long senderId FK
        Long receiverId FK
        Long messageId FK
        DateTime sentAt
    }

    Project_Message {
        Long projectId FK
        Long messageId FK
        DateTime linkedAt
    }

    Project_Review {
        Long projectId FK
        Long reviewId FK
        DateTime reviewedAt
    }

    User_Review {
        Long fromUserId FK
        Long toUserId FK
        Long reviewId FK
        DateTime reviewedAt
    }

    Category_Project {
        Long categoryId FK
        Long projectId FK
        DateTime categorizedAt
    }

    User_Transaction {
        Long payerId FK
        Long receiverId FK
        Long transactionId FK
        DateTime processedAt
    }

    Project_Transaction {
        Long projectId FK
        Long transactionId FK
        DateTime linkedAt
    }

    User_Notification {
        Long userId FK
        Long notificationId FK
        DateTime receivedAt
    }

    %% Ana İlişkiler - Crow's Foot Notation
    Users ||--o{ User_Project : "Bir kullanıcı birçok proje ilişkisi olabilir"
    Projects ||--o{ User_Project : "Bir proje birçok kullanıcı ilişkisi olabilir"
    
    Users ||--o{ Project_Bid : "Bir kullanıcı birçok teklif verebilir"
    Projects ||--o{ Project_Bid : "Bir proje birçok teklif alabilir"
    Bids ||--o{ Project_Bid : "Bir teklif birçok proje ilişkisi olabilir"
    
    Users ||--o{ User_Message : "Kullanıcı mesaj gönderebilir"
    Users ||--o{ User_Message : "Kullanıcı mesaj alabilir"
    Messages ||--o{ User_Message : "Bir mesaj birçok kullanıcı ilişkisi olabilir"
    
    Projects ||--o{ Project_Message : "Bir proje birçok mesaj içerebilir"
    Messages ||--o{ Project_Message : "Bir mesaj birçok proje ilişkisi olabilir"
    
    Projects ||--o{ Project_Review : "Bir proje birçok değerlendirme alabilir"
    Reviews ||--o{ Project_Review : "Bir değerlendirme birçok proje ilişkisi olabilir"
    
    Users ||--o{ User_Review : "Kullanıcı değerlendirme verebilir"
    Users ||--o{ User_Review : "Kullanıcı değerlendirme alabilir"
    Reviews ||--o{ User_Review : "Bir değerlendirme birçok kullanıcı ilişkisi olabilir"
    
    Categories ||--o{ Category_Project : "Bir kategori birçok proje barındırabilir"
    Projects ||--o{ Category_Project : "Bir proje birçok kategoriye ait olabilir"
    
    Users ||--o{ User_Transaction : "Kullanıcı ödeme gönderebilir"
    Users ||--o{ User_Transaction : "Kullanıcı ödeme alabilir"
    Transactions ||--o{ User_Transaction : "Bir işlem birçok kullanıcı ilişkisi olabilir"
    
    Projects ||--|| Project_Transaction : "Proje başına bir işlem olabilir"
    Transactions ||--|| Project_Transaction : "İşlem başına bir proje olabilir"
    
    Users ||--o{ User_Notification : "Her kullanıcı birçok bildirim alabilir"
    Notifications ||--o{ User_Notification : "Bir bildirim birçok kullanıcıya gönderilebilir"
```
