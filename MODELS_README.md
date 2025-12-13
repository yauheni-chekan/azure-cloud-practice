# Pet Grooming System - SQLAlchemy Models

This directory contains SQLAlchemy ORM models extracted from the pet grooming system diagrams, organized by microservice.

## Files

### `booking_service_models.py`
Contains models managed by the BookingService:
- **User** - Customer accounts
- **Pet** - Pet profiles owned by users
- **Booking** - Grooming appointments

### `groomer_service_models.py`
Contains models managed by the GroomerService:
- **Groomer** - Grooming service provider profiles
- **Review** - Customer reviews for groomers

## Features

### Database Compatibility
All models use a custom `GUID` type that provides cross-database UUID support:
- **PostgreSQL**: Uses native `UUID` type
- **SQL Server**: Uses native `UNIQUEIDENTIFIER` type
- **Other databases**: Falls back to `CHAR(36)` with string representation

### Enumerations
- **BookingStatus**: `SCHEDULED`, `COMPLETED`, `CANCELLED`
- **GroomerStatus**: `ACTIVE`, `INACTIVE`, `DELETED`

### Relationships
Models include properly configured relationships with cascade operations:
- User → Pets (one-to-many)
- User → Bookings (one-to-many)
- Pet → Bookings (one-to-many)
- Groomer → Reviews (one-to-many)

### Cross-Service References
Some foreign keys reference entities in other services (microservice architecture):
- `Booking.groomer_id` references `Groomer` in GroomerService
- `Review.booking_id` and `Review.user_id` reference BookingService entities

These are stored as plain UUID fields without foreign key constraints, as they cross service boundaries.

## Installation

```bash
pip install -r requirements.txt
```

## Usage Examples

### Basic Setup

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import Session
from booking_service_models import Base as BookingBase, User, Pet, Booking
from groomer_service_models import Base as GroomerBase, Groomer, Review

# Create engines for each service database
booking_engine = create_engine("postgresql://user:pass@localhost/booking_db")
groomer_engine = create_engine("postgresql://user:pass@localhost/groomer_db")

# Create tables
BookingBase.metadata.create_all(booking_engine)
GroomerBase.metadata.create_all(groomer_engine)
```

### Creating Records

```python
from sqlalchemy.orm import Session
from booking_service_models import User, Pet, Booking, BookingStatus
from datetime import datetime
import uuid

# Create a session
with Session(booking_engine) as session:
    # Create a user
    user = User(
        first_name="John",
        last_name="Doe",
        email="john.doe@example.com",
        phone="555-0123",
        bookings_taken=0
    )
    session.add(user)
    session.flush()  # Get the user_id
    
    # Create a pet
    pet = Pet(
        user_id=user.user_id,
        name="Buddy",
        breed="Golden Retriever",
        species="Dog",
        age=3,
        weight=65.5,
        special_instructions="Friendly but nervous around clippers"
    )
    session.add(pet)
    session.flush()
    
    # Create a booking
    booking = Booking(
        booking_date_time=datetime(2024, 12, 15, 10, 0),
        booking_status=BookingStatus.SCHEDULED,
        groomer_id=uuid.uuid4(),  # Would be a real groomer ID in production
        user_id=user.user_id,
        pet_id=pet.pet_id
    )
    session.add(booking)
    
    # Commit all changes
    session.commit()
```

### Querying with Relationships

```python
from sqlalchemy import select
from booking_service_models import User, Pet, Booking

with Session(booking_engine) as session:
    # Get a user with all their pets and bookings
    stmt = select(User).where(User.email == "john.doe@example.com")
    user = session.scalar(stmt)
    
    print(f"User: {user.first_name} {user.last_name}")
    print(f"Pets: {[pet.name for pet in user.pets]}")
    print(f"Bookings: {len(user.bookings)}")
    
    # Get all completed bookings for a pet
    stmt = select(Booking).where(
        Booking.pet_id == user.pets[0].pet_id,
        Booking.booking_status == BookingStatus.COMPLETED
    )
    completed_bookings = session.scalars(stmt).all()
```

### Working with Groomers

```python
from groomer_service_models import Groomer, Review, GroomerStatus

with Session(groomer_engine) as session:
    # Create a groomer
    groomer = Groomer(
        first_name="Jane",
        last_name="Smith",
        location="New York, NY",
        rating=4.8,
        review_count=156,
        complaint_count=2,
        total_bookings_count=200,
        specialization="Large Breeds",
        status=GroomerStatus.ACTIVE
    )
    session.add(groomer)
    session.flush()
    
    # Add a review
    review = Review(
        groomer_id=groomer.groomer_id,
        booking_id=uuid.uuid4(),  # From BookingService
        user_id=uuid.uuid4(),  # From BookingService
        rating=5.0,
        comment="Excellent service! Very gentle with my dog.",
        created_at=datetime.utcnow()
    )
    session.add(review)
    session.commit()
    
    # Search for active groomers by location
    stmt = select(Groomer).where(
        Groomer.location.like("%New York%"),
        Groomer.status == GroomerStatus.ACTIVE,
        Groomer.rating >= 4.5
    ).order_by(Groomer.rating.desc())
    
    top_groomers = session.scalars(stmt).all()
```

## Data Types Reference

| Schema Type | Python Type | SQLAlchemy Type | Description |
|------------|-------------|-----------------|-------------|
| GUID | `uuid.UUID` | `GUID` (custom) | Cross-database UUID support |
| string | `str` | `String(n)` | Variable length text |
| int | `int` | `Integer` | Whole numbers |
| decimal | `float` | `Numeric(p, s)` | Fixed precision decimals |
| datetime | `datetime` | `DateTime` | Date and time values |
| enum | `Enum` | `Enum(EnumClass)` | Enumerated values |

## Notes

### Microservice Architecture
These models are designed for a microservices architecture where:
- BookingService and GroomerService have separate databases
- Cross-service references use plain UUID fields, not foreign keys
- Communication between services happens via REST APIs and message queues

### Cascading Deletes
Relationships include cascade configurations:
- Deleting a User cascades to their Pets and Bookings
- Deleting a Pet cascades to its Bookings
- Deleting a Groomer cascades to their Reviews

### UUID Generation
Primary keys are automatically generated using `uuid.uuid4()` if not provided.

## Testing

To run basic tests on the models:

```python
# Test creating all tables
from booking_service_models import Base as BookingBase
from groomer_service_models import Base as GroomerBase

BookingBase.metadata.create_all(booking_engine)
GroomerBase.metadata.create_all(groomer_engine)

# Verify tables were created
from sqlalchemy import inspect
inspector = inspect(booking_engine)
print("BookingService tables:", inspector.get_table_names())

inspector = inspect(groomer_engine)
print("GroomerService tables:", inspector.get_table_names())
```

## Further Reading

- [SQLAlchemy 2.0 Documentation](https://docs.sqlalchemy.org/en/21/)
- [SQLAlchemy ORM Tutorial](https://docs.sqlalchemy.org/en/21/orm/quickstart.html)
- [Pet Grooming System Diagrams](docs/pet_grooming_diagrams.md)

