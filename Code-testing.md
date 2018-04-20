To evaluate the code for completeness and functionality, test cases were built with mocha and chai to evaluate all functions(including sprint1). <br>

All test cases and their output is here: 
![](https://github.com/dhsol1126/Software-Engineering/blob/master/pics/noname018.png)<br>

This test evaluates whether each function of the application performs as expected with the correct output, given an appropriate input. E.g., to create an account, given a login and a password, Mocha and Chai code checks if an account is created in the database and the application can then successfully sign in.

To launch the test: *npm run test* or *mocha src/test/setup.js src/test/sprint2_test.js*