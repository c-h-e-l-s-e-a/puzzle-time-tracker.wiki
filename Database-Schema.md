### Entities

- Manufacturer (or is PuzzleManufacturer a better name?)
- Puzzle
- Attempt
- Exercise
- Exercise_attempt


### Manufacturer

- id
- name

```
TABLE Manufacturer {
  ManufacturerId : INTEGER PRIMARY KEY
  Name : TEXT
}
```


### Puzzle

- id
- name
- manufacturer_identifier
- artist
- piece_count
- year
- image (later)
- link to listing (later)

```
TABLE Puzzle {
  PuzzleId : INTEGER PRIMARY KEY
  Name : TEXT
  ManufacturerId : INTEGER REFERENCES Manufacturer(ManufacturerID)
  Artist : TEXT
  PieceCount : INTEGER
  Year : INTEGER
}
```


### Attempt

- id
- puzzle_id
- build_style (fast vs casual)
- is_single_sitting (yes/no)
- is_finished (yes/no)
- sort_time (can be empty)
- total_time
- pieces_per_minute (PPM, calculated)
- remaining_pieces (only relevant if not completed; could be used for remaining pieces at 2 h?)
- attempt_number (not relevant if date present? calculated?)
- date
- notes

```
TABLE Attempt {
  AttemptId : INTEGER PRIMARY KEY
  PuzzleId : INTEGER REFERENCES Puzzle(PuzzleId)
  BuildStyle : ENUM('fast', 'slow')
}
```


### Exercise

- id
- name
- description


### Exercise_attempt

- id
- exercise_id
- time
- date
- notes


### Open questions

- naming conventions for tables, columns?
- syntax and case conventions for tables, columns?
- format for storing time?
- should id for each table just be `id` or be more descriptive?
- numeric type that doesn't allow negative numbers? (review type system)
- what to do for empty values (specifically at least manufacturer not known, no sort time, no finishing time)
- how to include an image?
- best practice for including a link?
- lots of small tables for any column with enumeration type?

### Notes to self:

- create types for reused enum types
