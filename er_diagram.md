# Entity Relationship Diagram - Freelancer Platform (Chen Notation)

```mermaid
erDiagram
    %% Ana Varlıklar (Entities) - Dikdörtgenler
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

    %% İlişkiler (Relationships) - Elmaslar
    Creates {
        DateTime createdAt
        String role
    }

    Submits {
        DateTime submittedAt
        String status
    }

    Receives {
        DateTime receivedAt
        String status
    }

    Sends {
        DateTime sentAt
        String status
    }

    Contains {
        DateTime linkedAt
        String context
    }

    Has {
        DateTime reviewedAt
        String type
    }

    Gives {
        DateTime givenAt
        String type
    }

    Categorizes {
        DateTime categorizedAt
        String priority
    }

    Pays {
        DateTime paidAt
        String method
    }

    Notifies {
        DateTime notifiedAt
        String priority
    }

    %% Nitelikler (Attributes) - Ovalar
    UserID {
        Long value
    }

    ProjectID {
        Long value
    }

    BidID {
        Long value
    }

    MessageID {
        Long value
    }

    ReviewID {
        Long value
    }

    CategoryID {
        Long value
    }

    TransactionID {
        Long value
    }

    NotificationID {
        Long value
    }

    %% Varlık-İlişki Bağlantıları
    Users ||--o{ Creates : "Bir kullanıcı birçok proje oluşturabilir"
    Projects ||--o{ Creates : "Bir proje bir kullanıcı tarafından oluşturulur"
    
    Users ||--o{ Submits : "Bir kullanıcı birçok teklif verebilir"
    Bids ||--o{ Submits : "Bir teklif bir kullanıcı tarafından verilir"
    
    Projects ||--o{ Receives : "Bir proje birçok teklif alabilir"
    Bids ||--o{ Receives : "Bir teklif bir proje için verilir"
    
    Users ||--o{ Sends : "Kullanıcı mesaj gönderebilir"
    Messages ||--o{ Sends : "Mesaj bir kullanıcı tarafından gönderilir"
    
    Projects ||--o{ Contains : "Bir proje birçok mesaj içerebilir"
    Messages ||--o{ Contains : "Mesaj bir projeye bağlı olabilir"
    
    Projects ||--o{ Has : "Bir proje birçok değerlendirme alabilir"
    Reviews ||--o{ Has : "Değerlendirme bir proje için verilir"
    
    Users ||--o{ Gives : "Kullanıcı değerlendirme verebilir"
    Reviews ||--o{ Gives : "Değerlendirme bir kullanıcı tarafından verilir"
    
    Categories ||--o{ Categorizes : "Bir kategori birçok proje barındırabilir"
    Projects ||--o{ Categorizes : "Proje bir kategoriye ait olabilir"
    
    Users ||--o{ Pays : "Kullanıcı ödeme gönderebilir"
    Transactions ||--o{ Pays : "İşlem bir kullanıcı tarafından yapılır"
    
    Users ||--o{ Notifies : "Her kullanıcı birçok bildirim alabilir"
    Notifications ||--o{ Notifies : "Bildirim bir kullanıcıya gönderilir"
```
