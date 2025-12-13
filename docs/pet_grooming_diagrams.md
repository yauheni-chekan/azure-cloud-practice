# Pet Grooming System Diagrams

## 1. Services Communication Diagram

This diagram shows how the three microservices communicate with each other and their respective databases.

```mermaid
flowchart LR
    subgraph External
        UC[User Client]
        GC[Groomer Client]
    end
    
    subgraph Services
        BS[BookingService]
        GS[GroomerService]
        CS[ComplaintService]
    end
    
    subgraph Message Broker
        SBQ[Service Bus Queue]
    end
    
    subgraph BookingDB [BookingService Database]
        UserDB[(User Schema)]
        PetDB[(Pet Schema)]
        BookingDB_Table[(Booking Schema)]
    end
    
    subgraph GroomerDB [GroomerService Database]
        GroomerDB_Table[(Groomer Schema)]
        ReviewDB[(Review Schema)]
    end
    
    UC -->|POST users, pets, bookings| BS
    UC -->|GET booking history| BS
    UC -->|POST reviews| BS
    UC -->|GET search groomers| BS
    UC -->|POST complaints| CS
    GC -->|POST groomers| GS
    BS -->|GET groomer availability| GS
    BS -->|POST groomer rating| GS
    BS -->|POST groomer reviews| GS
    BS -->|GET groomers with filters| GS
    CS -->|message| SBQ
    SBQ -->|consume| BS
    BS --- UserDB
    BS --- PetDB
    BS --- BookingDB_Table
    GS --- GroomerDB_Table
    GS --- ReviewDB
```

## 2. Database Tables Diagram (ERD)

Entity-Relationship diagram showing the database schema for each service.

```mermaid
erDiagram
    User {
        GUID userId PK
        string firstName
        string lastName
        string email
        string phone
        int bookingsTaken
    }
    
    Pet {
        GUID petId PK
        GUID userId FK
        string name
        string breed
        string species
        int age
        decimal weight
        string specialInstructions
    }
    
    Booking {
        GUID bookingId PK
        datetime bookingDateTime
        BookingStatus bookingStatus
        GUID groomerId FK
        GUID userId FK
        GUID petId FK
        decimal rating
    }
    
    Groomer {
        GUID groomerId PK
        string firstName
        string lastName
        string location
        decimal rating
        int reviewCount
        int complaintCount
        int totalBookingsCount
        string specialization
        GroomerStatus status
    }
    
    Review {
        GUID reviewId PK
        GUID groomerId FK
        GUID bookingId FK
        GUID userId FK
        decimal rating
        string comment
        datetime createdAt
    }
    
    User ||--o{ Pet : "owns"
    User ||--o{ Booking : "creates"
    Pet ||--o{ Booking : "booked for"
    Groomer ||--o{ Booking : "assigned to"
    Groomer ||--o{ Review : "receives"
    User ||--o{ Review : "writes"
    Booking ||--o| Review : "has"
```

### Table Ownership by Service

**BookingService manages:**
- User table
- Pet table
- Booking table

**GroomerService manages:**
- Groomer table
- Review table

### Enums

**BookingStatus**: 
- scheduled
- completed
- cancelled

**GroomerStatus**:
- active (accepting bookings)
- inactive (temporarily not accepting bookings)
- deleted (account deactivated)

## 3. Sequence Diagram - Complaint Flow

This diagram illustrates the asynchronous flow when a complaint is submitted.

```mermaid
sequenceDiagram
    participant Client
    participant CS as ComplaintService
    participant SBQ as Service Bus Queue
    participant BS as BookingService
    participant GS as GroomerService
    
    Client->>CS: POST /complaints (bookingId, description)
    CS->>CS: Add timestamp
    CS->>SBQ: Send message
    SBQ->>BS: Deliver message
    BS->>BS: Track complaint for groomer
    BS->>BS: Calculate complaint_rate = complaints / total_bookings
    BS->>GS: POST /groomers/{id}/rating (complaint_rate, total_bookings)
    GS->>GS: Derive composite score (e.g., effective_rating = avg_rating x (1 - complaint_rate))
    GS-->>BS: 200 OK
```

## 4. Sequence Diagram - Review Submission Flow

This diagram shows how users submit positive reviews after completing a booking.

```mermaid
sequenceDiagram
    participant Client
    participant BS as BookingService
    participant GS as GroomerService
    participant GroomerDB as Groomer Database
    participant ReviewDB as Review Database
    
    Client->>BS: POST /bookings/{bookingId}/review (rating, comment)
    BS->>BS: Verify booking is completed
    BS->>BS: Verify user owns booking
    BS->>GS: POST /groomers/{groomerId}/reviews
    GS->>ReviewDB: Insert review record
    GS->>GS: Calculate new average rating
    GS->>GroomerDB: Update groomer rating & reviewCount
    GS-->>BS: 201 Created
    BS-->>Client: 201 Review submitted
```

## 5. API Endpoints Summary

### BookingService
**User Management:**
- `POST /users` - Create user account
- `GET /users/{id}` - Get user details
- `PUT /users/{id}` - Update user account
- `DELETE /users/{id}` - Delete user account

**Pet Management:**
- `POST /users/{userId}/pets` - Add pet profile
- `GET /users/{userId}/pets` - Get all pets for user
- `GET /pets/{id}` - Get pet details
- `PUT /pets/{id}` - Update pet profile
- `DELETE /pets/{id}` - Delete pet profile

**Booking Management:**
- `POST /bookings` - Create new booking (requires petId)
- `GET /bookings/{id}` - Get booking details
- `PUT /bookings/{id}` - Update booking
- `DELETE /bookings/{id}` - Cancel booking
- `GET /users/{userId}/bookings` - Get booking history for user
- `GET /users/{userId}/bookings?status={status}` - Filter bookings by status

**Groomer Search:**
- `GET /groomers/search?location={location}&specialization={type}&minRating={rating}` - Search groomers

**Reviews:**
- `POST /bookings/{bookingId}/review` - Submit review for completed booking

**Health:**
- `GET /health` - Health check

### GroomerService
**Groomer Management:**
- `POST /groomers` - Create groomer profile
- `GET /groomers/{id}` - Get groomer details
- `PUT /groomers/{id}` - Update groomer profile
- `PATCH /groomers/{id}/status` - Update groomer status (active/inactive/deleted)
- `DELETE /groomers/{id}` - Delete groomer profile (soft delete - sets status to deleted)
- `GET /groomers/{id}/availability` - Get groomer availability

**Reviews & Ratings:**
- `POST /groomers/{id}/reviews` - Add review (called by BookingService)
- `GET /groomers/{id}/reviews` - Get all reviews for groomer
- `POST /groomers/{id}/rating` - Update groomer rating (legacy - from complaints)

**Search:**
- `GET /groomers?location={location}&specialization={type}&minRating={rating}` - Search/filter groomers

**Health:**
- `GET /health` - Health check

### ComplaintService
- `POST /complaints` - Submit complaint
- `GET /health` - Health check
