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


Reservations belong to an appointment they represent the why and the where. The last reservation assigned to an appointment is know as the current reservation and changing the current reservation is process called rescheduling with the appointment keeping a history of past reservations. 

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

A cancelled appointment can be restarted by assigning it to waiting status.







 






