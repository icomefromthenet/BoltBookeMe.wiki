The following describe the features that like this extension to offer. 

I would like for a Bolt User to create and maintain a work schedule, accept and confirm bookings, take payments through digital checkouts, utilise bolts content manager to allow custom content types be integrated into the booking process and export their schedule to external calendars.


The schedule should slot based and should offer:

1. Split workday into slots of configurable length. 
2. Slot should be available or reserved.
3. View the status of days slot in form of a schedule.

To manage their schedule the schedule engine required to support features like:

1. Allow repeat events like holidays, to reserve slots.
2. Allow an override to open reserved slots, e.g over-time rules.
3. Allow arbitrary size slots block to be reserved, e.g sick days.
4. Suggest next open slot(s) given required reservation length. 


A booking is the process of reserving one more slots in a schedule, the finished booking is a reservation. The schedule engine will support preventing reservations after a maximum in a given schedule day. Also it will be requires to enforce padding of a configurable number of slots been reservations and that no reservations are allowed to have overlapping slots.


Reservations will be collected into appointment an appointment represents the why and the where, the last reservation assigned to an appointment is know as the current reservation. Changing the current reservation is process called rescheduling. Appointments keep a history of past reservations. 

Rescheduling is the process of cancelling a reservation on a schedule thus freeing the slots and having a new block reserved. Cancelling a reservation being the first have of a reschedule and also an entire process of itself. 

Appointments have few status such as:

1. Waiting (No current reservations attached)



 






