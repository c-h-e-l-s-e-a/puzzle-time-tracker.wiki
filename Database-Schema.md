Model:

### Entities

- Puzzle
- Attempt
- Exercise
- Exercise_attempt


### Puzzle

- id
- title
- manufacturer_identifier
- manufacturer
- artist
- piece_count
- year
- image (later)
- link to listing (later)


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

- naming conventions for tables, columns
- format for storing time