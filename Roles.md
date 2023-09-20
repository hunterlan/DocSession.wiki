## Users 

They're people, who wants to have consultations with some doctors. They can:
* Create an appointment. It includes filling data, choosing date and doctor.
* Change an appointment. By email or phone number, they can change or cancel an appointment.
* Rate an appointment. After they visited a doctor (it should be confirmed by doctor), they can rate this appointment and this will create a rating for doctor.

If they're trying to reach doctor or admin pages, they should be redirected to forbidden page with proposition to return to main page.

## Doctors 
They're accepting users, cure them and so on. They can:
* Approve or reject an appointment. After a user request, doctor can approve (if everything is fine) or reject.
* Write a commentary to future appointment. If there were several appointments or there are some important details, it can be written in commentary to appointments.
* Change an appointment. Sometimes, something can happen and we can rearrange or cancel an appointment. 
* Set date of holidays. We're all people and need a rest

Doctors cannot check appointments through user system, so, this feature should be disabled, if doctor is already logged in.

## Admins 
They're guardians of management system. They can:
* Add doctors
* Change data about doctors
* Delete doctors

Meanwhile they're guardians, it doesn't mean that they can use data of doctor to login or user to see they appointments.