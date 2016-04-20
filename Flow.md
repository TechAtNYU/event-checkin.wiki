(numbers correspond to detailed descriptons below. If ID, Name, Email is "Yes" that means those fields are already in the api for that person's record)
* Possible people

| Number | RSVP'd |  ID | Name | Email |
|--------|--------|-----|------|-------|
|      1 | Yes    | Yes | Yes  | Yes   |
|      2 | No     | Yes | Yes  | Yes   |
|      3 | Yes    | No  | Yes  | Yes   |
|      4 | No     | No  | Yes  | Yes   |
|      5 | Yes    | No  | No   | Yes   |
|      6 | No     | No  | No   | Yes   |
|      7 | Yes    | No  | Yes  | No    |
|      8 | No     | No  | Yes  | No    |
|      9 | Yes    | Yes | Yes  | No    |
|     10 | No     | Yes | Yes  | No    |
|     11 | Yes    | Yes | No   | Yes   |
|     12 | No     | Yes | No   | Yes   |
|     13 | Yes    | Yes | No   | No    |
|     14 | No     | Yes | No   | No    |
|     15 | No     | No  | No   | No    |


1. Will swipe ID, be automatically check'd
2. Will swipe ID, asking checkin runner for override
3. Two cases
    * Case A: Not NYU Student
        - Press not student button
        - Enter name, will appear in typeahead
        - Click on that
        - check'd
    * Case B: ID not yet entered
        - Swipe ID, becomes a **1** in next encounter
        - Enter name, will appear in typeahead
        - Click on Name
        - check'd
4. Two cases:
    * Case A: Not NYU Student
        - Press not student button
        - Enter name
        - will ask checkin-runner for override
    * Case B: ID not yet entered
        - Swipe ID, becomes a **2** in next encounter
        - Enter name
        - will ask checkin-runner for override
5. Depending on case, will either press not student or swipe id
    * swiping id moves them to **1**
    * Both, enter name
    * Both enter email
    * Both check'd
6. Depending on case, will either press not student or swipe id
    * swiping id moves them to **2**
    * Both enter name
    * both enter email
    * both ask runner for override
7. Depending on case, will either press not student or swipe id
    * swiping id moves them to **1**
    * both enter name with typeahead, recongized
    * asked for email still
    * enter email
    * check'd
8. Depending on case, will either press not student or swipe id
    * swiping id moves them to **2**
    * both enter name, recognized
    * asked for email still
    * enter email
    * runner asked for override
9. Swipe id, recognized, asked for email, check'd
    * becomes a **1** on next encounter
10. Swipe id, recognized, asked for email, runner asked for override
    * becomes a **2** on next encounter
11. Swipe id, recongnized, check'd
12. Swipe id, recongized, runner asked for override
13. Swipe id, recognized, asked for email, check'd
    * becomes an **11** on next encounter
14. Swipe id, recognized, asked for email, runner asked for override
    * becomes a **12** on next encounter
15. Depending on case
    * Case A: Not a student
        - becomes a **3 or 4** on next
        - presses not a student
        - asked for name
        - asked for email
        - account created
        - runner asked for override
    * Case B: Is Student
        - becomes a **1 or 2** on next
        - swipes id
        - asked for name
        - asked for email
        - account created
        - runner asked for override
```
