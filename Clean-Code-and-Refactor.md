###Write Clean Code
#####Hypothesize Program
1. First of all, export the error as early as possible.
2. Almost all rules of writing clean code has exceptional conditions.
3. Open all warning options, or use -Werror.
4. Use prototype of function.
5. Do unit test if we have.

#####Use Assert
1. Use assert to verify your algorithm.
2. Handle user error, check the exporting function interface.
3. Be aware of the undefined behavior, as well as implemented behavior.
4. _DO_ _NOT_ waste time, add comments to complicated assert.
5. _DO_ _NOT_ apply asset on real errors, from user input, runtime error and exceptions.
6. If hypothesis something in one function implementation, add assert to this condition.
7. Use assert on something impossible.
8. _DO_ _NOT_ hide mistake in the implement of function, we can complain it with warning, instead of handle it silently.
9. Use different algorithm for verifying the result.
10. Check result after initialization.
11. Use assert eligible, do not abuse or leave it alone.

#####Sub-system defense
1. Add test code for sub-system
2. Wrapper sub-system API.
3. Eliminate the random element of error in code.
4. Flush the useless data
5. Avoiding there is one thing hardly happen in program.
6. Save debug information
7. Build sub-system checking, and run it in debug mode.
8. Each decision you made should be well considered.
9. Debug version and release version has quite different requirement.

#####Trace the program
1. Code coverage, add focus test on your code.

#####Write API from user's opinion
1. Split valid return value and error code in API.
2. _DO_ _NOT_ make API too complicated, if so, split this API to 2 APIs.
3. Make parameter clean
4. Make API caller clean, easy for read.
5. Add comments for rarely happened situations.

#####Pay more attention on Risk.
1. Take care of data type.
2. Take care of overflow and down flow.
3. Design clearly.
4. One API do one thing.
5. Avoiding unnecessary if-else
6. ?: should be used on simple result.
7. Keep the condition of loop simple
8. Keep compatibility
9. _DO_ _NOT_ mix different type of operations
10. Avoiding function has error code return, if not, should handle error code.

#####Illusion of program
1. Comment your rules of one function
2. Use as less global variable as you can
3. A function implement should not depend on other function
4. Keep function implemented simple, or split it.

#####Attitude
1. Error will never disappear.
2. Fix error ASAP.
3. Root cause error instead of just fix it.
4. Keep temp variable.
5. Take care of new feature
6. Clear code always result in error.
7. Avoiding work-around
8. Try good name.

----------------------------

###Questions when writing program:
1. If build the debug version ?
2. Fix bug or error in time ?
3. Finish the unit test of the code you write ?
4. Write focus test of new code added or echo change?
5. Enable warning as error ?
6. Perform code coverage in you program ?
7. Committed the tricky part of your code ?
8. Easy understand and maintained ?
9. Used Undefined or implemented defined feature ?
10. Checked the validity of parameters ?
11. Exported function throw warning
12. Static function assert
13. Any hypothesize in function ?
14. Assert for algorithm implementation ?
15. Assert for abnormal situation ?
16. Used secondary algorithm ?
17. Initialed all data you allocated ?
18. Related to random factor ?
19. Build sub-system test ?
20. Build sanity check ?
21. Variable over-flow or down-flow ?
22. Implemented your design 100% correctly ?
23. Process more than one thing in a function ?
24. Nested ? : ?
25. Isolate the specific code ?
26. Mixed different type of operation ?
27. Invoked one function may return error code ?
28. Passed data to static or global buffer ?
29. Function implement depend on other function ?
30. Used rarely used feature of language ?
31. Too clear implementation of function ?
32. Function easy for testing ?
33. Merged error code and valid value in function output ?
34. Exported function easy to understand ?
35. Root caused the error ?

----------------------------