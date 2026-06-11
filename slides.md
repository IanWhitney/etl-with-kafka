theme: Space, 4
footer: `https://z.umn.edu/etl-with-kafka`

# ETL With Kafka
## How to Spell T with EL

Ian Whitney<br>ASR Data Engineering<br>he/his

---

## Prior Art

- [Student Degree Progress](https://youtu.be/TghTjoc-Gig)
- [Introduction to Kafka Connect](https://www.youtube.com/watch?v=nq6S6DV1iUI)
- [Replicating a Database with Kafka Connect](https://z.umn.edu/kafka_replication)

---

## Background

- Goal of SDP
- Custom application

---

## ETL/ELT

- This is really just an ELT system with some bells and whistles

---

## E

- E is easy
- Prior art covers this
- Connect workers extract data from a table or from a custom query

---

## E
### Wrinkles

- In order to identify new records you need either a consistent monotonic ID or consistent increasing timestamp
- App has neither

---

## E
### Wrinkles

- Bulk extraction can solve this, but we don't want to extract every APAS ever every time

---

## E
### Wrinkles

- Developed Windowed Bulk approach

---

## L

- L is easy
- Prior art covers this
- Connect worker writes your data from Kafka to a table
- No wrinkles here!

---

## Kafka as preferred EL platform

---

## T

- Two main tools in the Kafka space
- kSQL and Flink
- kSQL in effectively deprecated, replaced by Flink
- And we don't currently run Flink

---

## T

- Oracle is an option
- Use either a view or materialized view that *selects* the data we want and *delivers* it to a new place

---

## [fit] T == EL

- Select is a synonym for Extract?
- And Deliver is a synonym for Load?

---

## EL as T

- First round of EL delivers raw report data to our database
- Subsequent rounds of EL deliver the Transformed data
- And we already have a platform designed for EL, Kafka

---

## EL as T
### Kafka Limitations

- Streams vs Boxes

- Streams constantly bring in new data
- There is no concept of 'done'
- You can join and transform streams and they will show you current state, but that state could change

- A box contains a defined set of data
- The data inside it will not change
- It can be combined or transformed and that new state will not change

---

## EL as T
### Stream Example

- Student credit total
- May change as new data comes in
- Will eventually settle into corectness when data for that student stops flowing in

---

## EL as T
### Box Example

- Compare two lists of courses to make sure they match
- Both lists need to be complete for this to work

---

## EL as T
### Wrinkles

- Kafka is built on a Stream model
- There is no built-in way to say that data is *done*
- If you need a box of data, you need to figure out how to identify when a box is complete

---

## EL as T
### Extracting a Box from a Stream

- Time based
- Metadata based

---

## EL as T
### Extracting a Box from a Stream
#### Time Based

- Determine how long it takes for data to arrive
- Wait 2x to 3x that time
- Extract your box

---

## EL as T
### Extracting a Box from a Stream
#### Time Based

[.column]

##### Pro
- blah blah

[.column]

##### Con
- blah blah

---

## EL as T
### Extracting a Box from a Stream
#### Metadata based

- Include a row count with your data as you extract it
- Extract data when the on-disk row count matches the metadata row count

---

## EL as T
### Extracting a Box from a Stream
#### Metadata based

[.column]

##### Pro
- blah blah

[.column]

##### Con
- blah blah

---

# [fit] Questions
