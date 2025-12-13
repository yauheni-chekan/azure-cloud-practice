# Online Pet Grooming Booking

**BookingService**: Manages grooming bookings, scheduling, and user accounts.

**GroomerService**: Handles groomer profiles, availability, and API for groomer info.

**ComplaintService**: Processes complaints and notifies BookingService via message broker.

## BookingService FR
- Create, update and delete users' accounts (connect to DB and create new records as well as update and delete in User table)
- Create, update, delete pet profiles for users (connect to DB and create new records as well as update and delete in Pet table)
- Create, update grooming bookings (connect to DB and create new records as well as update and delete in Booking table, reference petId)
- Get booking history for users (filter by status: scheduled, completed, cancelled)
- After receiving message from ComplaintService, track complaints for specific groomer and calculate complaint_rate = complaints / total_bookings, then send POST request to GroomerService with complaint_rate alongside total count of bookings
- After booking completion, allow users to submit reviews (rating + comment) and send to GroomerService with average review score (rating) and complaint_rate
- Call GroomerService API to check groomer availability before creating booking
- Search and filter groomers by specialization, location, minimum rating
- Create healthcheck endpoint

## BookingService NFR
- Service should be live 90% of time (up-time)
- Service should return 2**, 4** responses 9/10 times

## GroomerService FR
- Create, update, delete and get groomers' profiles (connect to DB and create new records as well as update, delete and get in Groomer table, including location, specialization, and status)
- Manage groomer status (active, inactive, deleted) - only active groomers appear in search results
- After receiving API POST request from BookingService with booking feedback (average review score/rating and complaint_rate), store and retrieve reviews for groomers (connect to DB and create new records in Review table)
- Calculate average rating based on all reviews (keep rating as "average review score" from normal feedback)
- Derive composite score internally (e.g., effective_rating = avg_rating × (1 - complaint_rate) or another simple formula) for internal use and search/filter operations
- Provide availability API endpoint to return groomer schedule (only for active groomers)
- Support search and filter operations (by location, specialization, minimum rating, status)
- Create healthcheck endpoint

## GroomerService NFR
- Service should be live 90% of time (up-time)
- Service should return 2**, 4** responses 9/10 times

## ComplaintService FR
- Create API POST endpoint to add complaint for specific booking, add timestamp to it and send to BookingService via message
- Create healthcheck endpoint

## ComplaintService NFR
- Service should be live 90% of time (up-time)
- Messages should always be delivered to consumer
