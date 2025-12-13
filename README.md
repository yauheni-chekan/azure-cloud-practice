# Azure Cloud Practice

This repository contains practical exercises and projects for learning Azure Cloud Platform development, focusing on microservices architecture, cloud-native design patterns, and distributed systems.

## Practice 1: Online Pet Grooming Booking System

### Overview

A microservices-based booking platform that enables pet owners to schedule grooming appointments, manage pet profiles, submit reviews, and file complaints. The system demonstrates key cloud architecture patterns including service decomposition, asynchronous messaging, and database-per-service.

### System Architecture

The application consists of three independent microservices:

#### 1. **BookingService**
- **Responsibility**: Central orchestrator for user accounts, pet profiles, and booking management
- **Database**: User, Pet, and Booking schemas
- **Key Features**:
  - User account management (CRUD)
  - Pet profile management with detailed information
  - Booking creation with groomer availability validation
  - Booking history and filtering (scheduled, completed, cancelled)
  - Review submission gateway
  - Groomer search and discovery

#### 2. **GroomerService**
- **Responsibility**: Manages groomer profiles, ratings, reviews, and availability
- **Database**: Groomer and Review schemas
- **Key Features**:
  - Groomer profile management (CRUD)
  - Status management (active, inactive, deleted)
  - Review storage and retrieval
  - Rating calculation based on all reviews
  - Availability scheduling
  - Search support (location, specialization, rating filters)

#### 3. **ComplaintService**
- **Responsibility**: Processes customer complaints and triggers rating updates
- **Database**: Stateless (or lightweight complaint storage)
- **Key Features**:
  - Complaint submission endpoint
  - Asynchronous message dispatch to BookingService
  - Timestamp tracking

### Communication Patterns

#### Synchronous (REST API)
- **BookingService → GroomerService**:
  - Check groomer availability before booking
  - Submit reviews after booking completion
  - Search groomers with filters
  
#### Asynchronous (Message Broker)
- **ComplaintService → BookingService**:
  - Via Azure Service Bus Queue
  - Fire-and-forget pattern for complaint processing
  - Ensures durability and decoupling

### Database Design

#### BookingService Database
- **User Table**: firstName, lastName, email, phone, bookingsTaken
- **Pet Table**: name, breed, species, age, weight, specialInstructions
- **Booking Table**: bookingDateTime, status, groomerId, userId, petId, rating

#### GroomerService Database
- **Groomer Table**: firstName, lastName, location, rating, reviewCount, complaintCount, totalBookingsCount, specialization, status
- **Review Table**: groomerId, bookingId, userId, rating, comment, createdAt

### Documentation Artifacts

#### 📄 `/docs/pet_grooming_booking.md`
Functional and Non-Functional Requirements (FR/NFR) for all three services:
- Detailed functional requirements for each service
- Performance and reliability NFRs (90% uptime, 9/10 success rate)
- Service responsibilities and interactions

#### 📊 `/docs/pet_grooming_diagrams.md`
Comprehensive system diagrams using Mermaid:
1. **Services Communication Diagram** - Shows service interactions and database ownership
2. **Database ERD** - Complete schema with relationships
3. **Complaint Flow Sequence Diagram** - Asynchronous message processing
4. **Review Submission Flow Sequence Diagram** - Synchronous API calls
5. **API Endpoints Summary** - Complete REST API documentation

#### 🗄️ **SQLAlchemy Models** (NEW)
Database models extracted from the ERD diagrams:
- `booking_service_models.py` - User, Pet, Booking models
- `groomer_service_models.py` - Groomer, Review models
- `database_init.py` - Database initialization and setup utilities
- `example_usage.py` - Comprehensive usage examples
- `MODELS_README.md` - Detailed model documentation and API reference

### Key Features

#### Priority 1 Features (Implemented)
✅ **Pet Profiles** - Manage detailed pet information with special instructions  
✅ **Booking History** - View and filter past and scheduled appointments  
✅ **Reviews & Ratings** - User feedback system with comment support  
✅ **Groomer Search** - Filter by location, specialization, and minimum rating  

#### Core Functionality
- User and groomer account management
- Real-time availability checking
- Booking lifecycle management (create, update, cancel)
- Complaint processing with async messaging
- Soft delete support for groomers

### Technology Stack (Intended)

- **Services**: ASP.NET Core / Node.js / Python
- **Databases**: Azure SQL Database (or PostgreSQL)
- **Message Broker**: Azure Service Bus Queue
- **API Gateway**: Azure API Management
- **Hosting**: Azure App Services / Azure Container Apps
- **Monitoring**: Azure Application Insights

### Design Patterns & Best Practices

✅ **Microservices Architecture** - Independent, loosely coupled services  
✅ **Database per Service** - Data isolation and autonomy  
✅ **API Gateway Pattern** - Centralized routing and search  
✅ **Asynchronous Messaging** - Event-driven complaint handling  
✅ **Soft Delete** - Data retention for compliance  
✅ **RESTful APIs** - Standard HTTP verbs and status codes  

### Getting Started

1. **Review Documentation**:
   ```bash
   # Read FR/NFR
   cat docs/pet_grooming_booking.md
   
   # View diagrams (in Markdown preview)
   # Open docs/pet_grooming_diagrams.md in VS Code or GitHub
   
   # Read model documentation
   cat MODELS_README.md
   ```

2. **Understand the Architecture**:
   - Start with the Services Communication Diagram
   - Review the Database ERD to understand data relationships
   - Study the sequence diagrams for interaction flows

3. **Setup Database Models** (NEW):
   ```bash
   # Install dependencies
   pip install -r requirements.txt
   
   # Initialize databases and seed sample data
   python database_init.py --action seed
   
   # Run example usage
   python example_usage.py
   ```

4. **Implementation** (Future):
   - Create Azure resources (App Services, SQL Databases, Service Bus)
   - Implement each service independently using the provided models
   - Configure Service Bus for async messaging
   - Deploy and test integration

### Learning Objectives

- Understand microservices decomposition strategies
- Design independent, scalable service boundaries
- Implement synchronous vs asynchronous communication patterns
- Model database schemas for distributed systems
- Apply cloud-native architecture principles
- Document system design with FR/NFR and diagrams

### References

- **Azure Documentation**: [Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- **Microservices Patterns**: [microservices.io](https://microservices.io/)

---

## Project Structure

```
azure-cloud-practice/
├── docs/
│   ├── pet_grooming_booking.md         # FR/NFR specifications
│   └── pet_grooming_diagrams.md        # Mermaid diagrams
├── booking_service_models.py           # SQLAlchemy models for BookingService
├── groomer_service_models.py           # SQLAlchemy models for GroomerService
├── database_init.py                    # Database initialization utilities
├── example_usage.py                    # Model usage examples
├── requirements.txt                    # Python dependencies
├── MODELS_README.md                    # Model documentation
├── LICENSE
└── README.md
```

## License

MIT License - See LICENSE file for details.
