# Entity Relationship Diagram - Freelancer Platform (Crow's Foot Notation)

```mermaid
erDiagram
    BaseEntity {
        Long id PK
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        Long createdBy FK
        DateTime deletedAt
    }

    Users {
        Long id PK
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        Long createdBy FK
        DateTime deletedAt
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
    }

    Projects {
        Long id PK
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        Long createdBy FK
        DateTime deletedAt
        String title
        String description
        Long categoryId FK
        Double budgetMin
        Double budgetMax
        DateTime deadline
        Long employerId FK
        Long selectedBidId FK
        String status
        String attachment
        Integer views
    }

    Bids {
        Long id PK
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        Long createdBy FK
        DateTime deletedAt
        Long projectId FK
        Long freelancerId FK
        Double price
        Integer durationDays
        String coverLetter
        String status
    }

    Messages {
        Long id PK
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        Long createdBy FK
        DateTime deletedAt
        Long projectId FK
        Long senderId FK
        Long receiverId FK
        String content
        DateTime dateSent
        Boolean isRead
    }

    Reviews {
        Long id PK
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        Long createdBy FK
        DateTime deletedAt
        Long projectId FK
        Long fromUserId FK
        Long toUserId FK
        Integer rating
        String comment
        DateTime dateGiven
    }

    Categories {
        Long id PK
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        Long createdBy FK
        DateTime deletedAt
        String name
        String description
    }

    Transactions {
        Long id PK
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        Long createdBy FK
        DateTime deletedAt
        Long projectId FK
        Long payerId FK
        Long receiverId FK
        Double amount
        String status
        DateTime paymentDate
    }

    Notifications {
        Long id PK
        DateTime createdAt
        DateTime updatedAt
        Boolean isActive
        Long createdBy FK
        DateTime deletedAt
        Long userId FK
        String type
        String message
        Boolean isRead
    }

    %% Relationships with Crow's Foot Notation
    Users ||--o{ Projects : "Bir kullanıcı birçok proje oluşturabilir (1-N)"
    Users ||--o{ Bids : "Bir kullanıcı birçok teklif verebilir (1-N)"
    Projects ||--o{ Bids : "Bir proje birçok teklif alabilir (1-N)"
    Users ||--o{ Messages : "Kullanıcı mesaj gönderebilir (1-N)"
    Users ||--o{ Messages : "Kullanıcı mesaj alabilir (1-N)"
    Projects ||--o{ Messages : "Her mesaj bir projeye bağlı olabilir (1-N)"
    Projects ||--o{ Reviews : "Her proje birçok değerlendirme alabilir (1-N)"
    Users ||--o{ Reviews : "Kullanıcı değerlendirme verebilir (1-N)"
    Users ||--o{ Reviews : "Kullanıcı değerlendirme alabilir (1-N)"
    Categories ||--o{ Projects : "Her kategori birçok proje barındırabilir (1-N)"
    Users ||--o{ Transactions : "Kullanıcı ödeme gönderebilir (1-N)"
    Users ||--o{ Transactions : "Kullanıcı ödeme alabilir (1-N)"
    Projects ||--|| Transactions : "Proje başına bir işlem olabilir (1-1)"
    Users ||--o{ Notifications : "Her kullanıcı birçok bildirim alabilir (1-N)"
    Users ||--o{ BaseEntity : "created_by"
```
