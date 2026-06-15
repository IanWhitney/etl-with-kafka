theme: Space, 4
footer: `https://z.umn.edu/etl-with-kafka`
fit-header: #, ##

# ETL With Kafka
## How to Spell T with EL

Ian Whitney
ASR Data Engineering
he/his

---

## Prior Art

- [Student Degree Progress](https://youtu.be/TghTjoc-Gig)
- [Introduction to Kafka Connect](https://www.youtube.com/watch?v=nq6S6DV1iUI)
- [Replicating a Database with Kafka Connect](https://z.umn.edu/kafka_replication)

---

## Quick Overview

- Custom SDP application grabs student APAS reports
- Data is saved for analysis and reporting
- It's an ELT system, with some bells and whistles

---

## Removing Custom Code

- When SDP was written we had no tool for ELT
- Now we do: Apache Kafka

---

## Extract

- Extract is easy
- Prior art covers this
- Connect workers extract data from a table or from a custom query

---

## Extract
### Wrinkles

[.column]

- In order to identify new records you need either a consistent monotonic ID or consistent increasing timestamp
- App has neither

[.column]

```sql
SELECT
    *
FROM
    source_table
WHERE
    created_at > time_cutoff
    OR
    id > id_cutoff
```

---

## Extract
### Wrinkles

[.column]

- Bulk extraction can solve this, but we don't want to extract every APAS ever every time

[.column]

```sql
SELECT
    *
FROM
    source_table
```

---

## Extract
### Wrinkles

[.column]

- Developed Windowed Bulk approach

[.column]

```sql
SELECT
    *
FROM
    source_table
WHERE
    created_at BETWEEN
    (sysdate - interval '120' second)
    AND
    (sysdate - interval '30' second)
```
---

## Load

- Load is easy
- Prior art covers this
- Connect worker writes your data from Kafka to a table
- `upsert` ensures no duplicate rows
- No wrinkles here!

---

# Kafka Covers E and L
## What about T?

---

## Transform

- Two main tools in the Kafka space
- kSQL and Flink
- kSQL is effectively deprecated, replaced by Flink
- And we don't currently run Flink

---

## Transform

- Oracle is an option
- Use either a view or materialized view that **selects** the data we want and **delivers** it to a new place

---

# Wait

---

## [fit] **Selecting** data and **delivering** it to a new place
### [fit] That's just Extract and Load

---

## [fit] T == EL

---

## T as EL

- First round of EL delivers raw report data to our database
- Subsequent rounds of EL deliver the Transformed data
- And we already have a platform designed for EL, Kafka

---

# But First

---

## T as EL
### Data Models

[.column]

#### Stream

- Constantly bring in new data, there is no 'done'

[.column]

#### Box

- Contains a static set of data. Each box is 'done'

---
[.footer: https://www.flickr.com/photos/abrinsky]

## T as EL
### Stream

[.column]

- May change as new data comes in
- Will eventually settle into correctness

[.column]

![inline fill](images/stream.jpg)

[.footer: https://www.flickr.com/photos/autohistorian]

---

## T as EL
### Stream

[.column]

- This will count credits as data streams in
- Eventually all credits will stream through and our count will be accurate

[.column]


```sql
SELECT
    id,
    count(credits) as total_credits
FROM
    my_table
```

---

## T as EL
### Box

[.column]

- Static set of data
- Data is 'done' and ready for the next step

[.column]

![inline fill](images/box.jpg)

---

## T as EL
### Box

[.column]

- We want to extract courses that are in one table but not another
- We need all the courses to be done, boxed up and ready to go
- Otherwise will find false positives

[.column]


```sql
SELECT
    my_table.id,
    my_table.course_id
FROM
    my_table
LEFT JOIN other_table ON
    my_table.id = other_table.id
    AND my_table.course_id = other_table.course_id
WHERE
    other_table.course_id IS NULL
```

---

## T as EL
### Wrinkles

[.column]

- Kafka is built on a Stream model
- There is no built-in way to say that data is *done*
- If you need a box of data, you need to figure out how to identify when a box is complete

[.column]

![inline fill](images/stream.jpg)

---

## T as EL
### [fit] Extracting a Box from a Stream

- Time based
- Metadata based

---

## T as EL
### Time Based

[.column: width(2) ]

- Determine how long it takes for data to arrive
- Wait 2x to 3x that time
- Extract your box

[.column: width(4) ]

```sql
SELECT
    my_table.id,
    my_table.course_id
FROM
    my_table
LEFT JOIN other_table ON
    my_table.id = other_table.id
    AND my_table.course_id = other_table.course_id
WHERE
    other_table.course_id IS NULL
    AND my_table.created_at < (sysdate - INTERVAL '5' minute)
```

---

## T as EL
### Time Based

[.column]

##### Pro
- Queries are easy to implement

[.column]

##### Con
- Time is untrustworthy
- You are relying on performance being consistent

---

## T as EL
### Metadata Based

- Include a row count with your data as you extract it
- Extract data when the on-disk row count matches the metadata row count

---

## T as EL
### Metadata Based

[.column]

| `id` | `credits` | `metadata` |
| --- | --- | --- |
| 1 | 2.0 | 2 |
| 1 | 3.0 | 2 |

[.column]

```sql
SELECT
    my_table.id,
    count(my_table.credits) as credit_count
FROM my_table
INNER JOIN (
    SELECT
        id,
        count(0) actual_row_count
    FROM my_table
    GROUP BY id
) actual
ON
    my_table.id = actual.id
    AND my_table.metadata = actual.metadata
GROUP BY my_table.id
```

---

## T as EL
### Metadata Based

[.column]

##### Pro
- Not affected by performance or time

[.column]

##### Con
- Queries are more complicated
- Your tables all end up with an extra metadata column

---

# [fit] Questions?
