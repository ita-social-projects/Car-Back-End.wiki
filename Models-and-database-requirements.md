## 1. Notifications
* description - not null, 1..400
## 2. Messages
* text - not null, 1..400
## 3. User
* name - not null, 1..64
* surname - not null, 1..64
* email - not null, unique, 450 max
* location - (may be a separate table?) null, 100 max
* position - null, 0..100
## 4. Journey (add a type of journey?) 
* comments - null, up to 100
* countOfSeats - 1..8
## 5. Addresses
* city - not null, 2..50
* street - not null, 2..50
## 6. Schedule (may be extended?)
* name - not null, 2..50
## 7. UserPreferences
* comments - null, 0..100
## 8. Cars
* color - (may be a separate table?) not null, 2..25
* plateNumber - not null, 4..10 (only letters(upper or lower case), digits or dashes)

