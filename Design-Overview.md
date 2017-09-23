The following describe the features that like this extension to offer. 

I would like for a Bolt user to create and maintain a work schedule, accept and confirm bookings, take payments through digital checkouts, utilise bolts content manager to allow custom content types be integrated into the booking process, export their schedule to external calendars and record payments and costs into a local ledger that can be export to invoice/accounting tools. 


The schedule should slot based and support:
1. Split workday into slots of configurable length. 
2. Slot should be available or reserved.
3. View the status of days slot in form of a schedule.

To manage their schedule the engine will support:
1. Allow repeat events like holidays, to reserve slots.
2. Allow an override to open reserved slots, e.g over-time rules.
3. Allow arbitrary size slots block to be reserved, e.g sick days.
4. Suggest next open slot(s) given required reservation length. 

A booking is the process of reserving one more slots in a schedule, the finished booking is a reservation. The schedule engine will prevent new reservations after a maximum in a given schedule day, the engine will enforce padding a number of slots before and after a reservation and ensure that no reservations overlap.

Reservations belong to an appointment with appointments representing the why and the where. The last reservation assigned to an appointment is know as the current reservation and changing the current reservation is called rescheduling with the appointment keeping a history of past reservations. 

Rescheduling is two step process:
1. Cancelling a reservation on a schedule thus freeing the slots and is also an entire process of itself.
2. Reserving a new block of available slots. 

Appointments exist in the follow roles:
1. Waiting (No current reservations attached but waiting for slot to be assigned).
2. Assigned (Has current reservation that has future date).
3. Cancelled (No current reservations).
4. Completed (Reservation has passed into history).

Appointment will have the following life cycle.
1. Waiting -> Assigned -> Completed.
2. Waiting -> Assigned -> Cancelled.
3. Waiting -> Cancelled. 

A cancelled appointment can be restarted by assigning it to a waiting status.

Payments are expected to be taken during the booking process but not through credit cards but supported third platforms like PayPal with processes such as refunds managed from the providers. 

BookMe will maintain a log of payments/costs during bookings in a transaction ledger. The application will allow  other payment types like bank transfers as manual entries. 

Reversals done from payment providers will be the responsibility of the bolt user reverse through reversal transactions and with transactions related to appointments BookMe classifies appointments into paid and outstanding categories. 

Costings of an appointment are defined through a 'package', representing a set of services provided during an appointment and during the initial booking one or more packages are assigned with later additions and subtractions supported.  
 

Email is the primary communication with BookMe providing the following email points.

1. Confirmation of Booking Received 
2. Confirmation of booking confirmed by bolt user.
3. Cancellation Booking.
4. Rescheduling Confirmation. 
5. Post Completion thank you. 

We expect notification of payments to be sent by the providers and invoices managed by third party tools. 




 






