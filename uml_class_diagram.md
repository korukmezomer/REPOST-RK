# UML Class Diagram - Freelancer Platform

```mermaid
classDiagram
    class BaseEntity {
        +Long id
        +DateTime createdAt
        +DateTime updatedAt
        +Boolean isActive
        +Long createdBy
        +DateTime deletedAt
    }

    class Users {
        +String name
        +String email
        +String password
        +String role
        +String bio
        +String skills
        +Double ratingAverage
        +Integer totalReviews
        +String location
        +Boolean isVerified
    }

    class Projects {
        +String title
        +String description
        +Long categoryId
        +Double budgetMin
        +Double budgetMax
        +DateTime deadline
        +Long employerId
        +Long selectedBidId
        +String status
        +String attachment
        +Integer views
    }

    class Bids {
        +Long projectId
        +Long freelancerId
        +Double price
        +Integer durationDays
        +String coverLetter
        +String status
    }

    class Messages {
        +Long projectId
        +Long senderId
        +Long receiverId
        +String content
        +DateTime dateSent
        +Boolean isRead
    }

    class Reviews {
        +Long projectId
        +Long fromUserId
        +Long toUserId
        +Integer rating
        +String comment
        +DateTime dateGiven
    }

    class Categories {
        +String name
        +String description
    }

    class Transactions {
        +Long projectId
        +Long payerId
        +Long receiverId
        +Double amount
        +String status
        +DateTime paymentDate
    }

    class Notifications {
        +Long userId
        +String type
        +String message
        +Boolean isRead
        +DateTime createdAt
    }

    BaseEntity <|-- Users
    BaseEntity <|-- Projects
    BaseEntity <|-- Bids
    BaseEntity <|-- Messages
    BaseEntity <|-- Reviews
    BaseEntity <|-- Categories
    BaseEntity <|-- Transactions
    BaseEntity <|-- Notifications

    Users --> Projects : "Bir kullanıcı birçok proje oluşturabilir (1-N)"
    Users --> Bids : "Bir kullanıcı birçok teklif verebilir (1-N)"
    Projects --> Bids : "Bir proje birçok teklif alabilir (1-N)"
    Users --> Messages : "Kullanıcı mesaj gönderebilir (1-N)"
    Users --> Messages : "Kullanıcı mesaj alabilir (1-N)"
    Projects --> Messages : "Her mesaj bir projeye bağlı olabilir (1-N)"
    Projects --> Reviews : "Her proje birçok değerlendirme alabilir (1-N)"
    Users --> Reviews : "Kullanıcı değerlendirme verebilir (1-N)"
    Users --> Reviews : "Kullanıcı değerlendirme alabilir (1-N)"
    Categories --> Projects : "Her kategori birçok proje barındırabilir (1-N)"
    Users --> Transactions : "Kullanıcı ödeme gönderebilir (1-N)"
    Users --> Transactions : "Kullanıcı ödeme alabilir (1-N)"
    Projects --> Transactions : "Proje başına bir işlem olabilir (1-1)"
    Users --> Notifications : "Her kullanıcı birçok bildirim alabilir (1-N)"
```
