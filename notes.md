## Predictions (Task 1)
 
| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | ... | ... |
| C2 | ... | ... |
| C3 | ... | ... |
| C4 | ... | ... |
| C5 | ... | ... |
| Order of D1 to D5 | ... | ... |
## Hoisting,
ReferenceError: Cannot access uninitialized variable.
1. G2 and G3 look similar. Why did only G3 change the original object?
In G2, the spread operator (...) created a new object, so changing the copy did not affect the original. In G3, both variables refer to the same object, so changing same.obtained also changed record.obtained.
2. Why is F2 undefined, and how would you fix it?
F2 is undefined because arrow functions do not have their own this. We can fix it by using a normal object method: read() { return this.label; }.
3. When is ?? better than || ?
The ?? operator is better when we want to use a default value only if the value is null or undefined. Unlike ||, it does not replace valid values like 0 or false.
4. Which error name did JSON.parse produce for single-quoted text? 
JSON.parse produced a SyntaxError because JSON requires double quotes around property names and string values.
5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?
JSON.stringify() converts an object into a JSON string so it can be stored in localStorage. JSON.parse() converts that string back into a JavaScript object when we retrieve it.
 <!-- Test backup tools"> 
 ## Storage and security

1. The hostile record did not appear because loadRecords() validates each record before displaying it. The invalid course value was rejected.

2. The two defences were validating data when loading it and using textContent instead of innerHTML. These prevent invalid records and stop user input from being treated as HTML.

3. Client-side validation alone is never enough because users can bypass it. The server must also validate data before accepting or storing it.

## Bug log (Task 7)

| # | Symptom (what I saw) | Cause | Fix |
|---|----------------------|-------|-----|
| 1 | double returned undefined | Missing return statement | Added return |
| 2 | Numbers sorted incorrectly | Default sort behavior | Added numeric comparator |
| 3 | 50% was not passing | Wrong comparison operator | Changed > to >= |
| 4 | Total gave incorrect result | Loop ran one extra time | Changed <= to < |
| 5 | Average of empty array caused error | Reduce had no initial value | Added empty check and initial value |
| 6 | Wrong records were removed | Assignment used instead of comparison | Used !== |
| 7 | Cheap names were not returned | forEach does not return an array | Used map |
| 8 | Original record was modified | Same object reference was used | Used spread operator |
| 9 | Invalid JSON caused an error | No error handling | Added try...catch |
| 10 | Invalid course code was accepted | Regex was not anchored | Added ^ and $ |
