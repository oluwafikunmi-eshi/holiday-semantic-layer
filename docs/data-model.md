## Data Model

## fct_bookings
One row is one booking 

| Column | Why we need it |
|---|---|
| booking_id | Identifies the booking |
| customer_id | Identifies who made the booking |
| booking_date | Tells us which month it was sold |
| current_price | The lateset proce after any discounts |
| departure_date | Tells us when they depart |
| hotel_id | Identifies the hotel |
| cancellation_date | Tells us when a booking was cancelled |
| cancellation_reason | Why a booking was cancelled |

## fct_refunds 
One row is one refund 

| Column | Why we need it |
|---|---|
| refund_id | Identifies the refund |
| booking_id | Identifies which booking was refunded |
| refund_date | When the refund was made |
| refund_amount | What amount was refunded |
| refund_type | price_reduction or compensation. Only compensation is subtracted from revenue |
| refund_reason | The reason for the refund |


## fct_booking_price_changes
One row is one price a booking has had. 
Each booking's original price is recorded here as its first row. A new row is added whenever the price changes.


| Column | Why we need it |
|---|---|
| booking_id | Identifies which booking the price belongs to |
| changed_at | Date and time this price started |
| price | The price agreed at the moment, after any discounts |
| change_reason | Why the price was set or changed |


## dim_hotel
One row is one hotel.

| Column | Why we need it |
|---|---|
| hotel_id | Identifies the hotel and links to bookings |
| hotel_name | Shows which hotel it is |
| hotel_country | Lets us filter and group by country, such as Spain |

## dim_customer
One row is one customer.

| Column | Why we need it |
|---|---|
| customer_id | Identifies the customer and links to bookings |
| customer_country | Where the customer is booking from | 


## dim_date
One row is one day.

| Column | Why we need it |
|---|---|
| date_day | The date, which other tables match to |
| month | Lets us group by month |
| year | Keeps December 2026 separate from December 2027 |


## Assumptions

- One hotel per booking.
- A booking can be cancelled only once.
- Rebooking after a cancellation creates a new booking ID.
- A customer's country does not change.
- All prices are in GBP.
- Payments are not tracked.
- Customers who travel are assumed to have paid in full.
- The holiday price cannot change after the customer departs.
- If money is returned because the price was lowered, the refund type is
  price_reduction. It is not subtracted from revenue again.
- If money is returned to make up for a problem and the price stays the same,
  the refund type is compensation. It is subtracted from revenue.

## Table rules

- Each booking has at least one price row: its original price.
- booking_id and changed_at together are unique in the price history.
- current_price matches the latest price in the history.
- refund_id is unique, and every refund belongs to a booking