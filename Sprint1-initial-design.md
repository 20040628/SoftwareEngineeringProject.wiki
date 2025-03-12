# Sprint1 Initial Design

## UI Design

### Client interface

#### Register interface

<img src="assets/1741789085846.png" width="300" alt="1741789085846">

#### Login interface

<img src="assets/1741789288608.png" width="300" alt="1741789288608">

#### View the map and all scooters interface

<img src="assets/1741788955194.png" width="300" alt="1741788955194">

#### Rent scooter interface

<img src="assets/1741788809435.png" width="300" alt="1741788809435">

#### My center interface

<img src="assets/1741788283048.png" width="300" alt="74178828304">

### Administrator interface

#### Add scooter interface

<img src="assets/1741789392038.png" width="500" alt="1741789392038">

## Database Design

- Scooter
  - SID
  - Location
  - Status：available or not
  - Price_per_hour/ day/week
  - Last_maintaenance
  - Created_at
- Rental
  - RID
  - UID or (AID + Username + Email + Age + Payment _method)
  - SID
  - Start_time
  - End_time
  - Total_price
  - Status
  - Created_at
- User
  - UID
  - Username
  - Birthday
  - Email
  - Password_hash
  - Payment_method：long-term payment methods
  - Creadted_at
  - Updated_at
  - Type: user or admin
- Payment
  - PID
  - UID
  - RID
  - Amount
  - Payment_method
  - Status：The status of the payment process
  - Transaction_time
- Feedback
  - FID
  - UID
  - Content
  - Kind：Issue or fault
  - Priority
  - Status：Be processed or not
  - Created_time

