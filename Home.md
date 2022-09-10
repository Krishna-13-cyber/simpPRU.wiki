# Adding features to simpPRU

This is a Google Summer of Code 2022 project that builds upon the work done in GSoC 2021 to make programming the PRU easier for beginners with the aim of:
1.  Add the python test suite to Github Actions
2. Add status button for the current status of PRU's
3. Add support for bitshift assignment operators and bitwise assignment and,or operators in arithmetic operators
4. Add support for add, subtract, multiple, divide assignment operators
5. Update the grammar so that return statements can be called anywhere in a function
6. Improved error handling by adding column number for precise error location 
7. Add support of compiler flags in simpPRU
8. Add support for unary increment and decrement operators
9. Add support for conditional operators
10. Benchmarking the results of ring testing with simpPRU

This will make the overall language more robust and complete, which will help beginners learning to use the PRU or experienced users prototyping something on the PRU.

## Project Details
* Name: Krishna Narayanan
* Mentors: Vedant Paranjape, Archisman Dey, Pratim Ugale
* Organization: BeagleBoard.org
* Proposal Page: [Improvements to simpPRU on eLinux](https://elinux.org/BeagleBoard/GSoC/2022_Proposal/Adding_features_to_simpPRU)
* Code: https://github.com/VedantParanjape/simpPRU/pulls
* Project Page: https://summerofcode.withgoogle.com/programs/2022/projects/atWuie8j
* Progress log: https://forum.beagleboard.org/t/weekly-progress-report-adding-features-to-simppru/32347
* Introductory Video: https://youtu.be/a_C_wTEzJJo

## Table of Contents
* [What is the PRU?](https://github.com/Krishna-13-cyber/simpPRU/wiki#what-is-the-pru)
* [What is simpPRU?](https://github.com/Krishna-13-cyber/simpPRU/wiki#what-is-simppru)
* [Brief Overview of Technical Stack of simpPRU](https://github.com/Krishna-13-cyber/simpPRU/wiki#brief-overview-of-technical-stack-of-simppru)
* [Contributions](https://github.com/Krishna-13-cyber/simpPRU/wiki#brief-overview-of-technical-stack-of-simppru)
    * [Add the exit codes to python testsuite](https://github.com/Krishna-13-cyber/simpPRU/wiki#1-add-the-exit-codes-to-python-testsuite)
    * [Add auto toggle status button for the current status of PRU](https://github.com/Krishna-13-cyber/simpPRU/wiki#2-add-auto-toggle-status-button-for-the-current-status-of-PRU)
    * [Add support for add subtract multiple and divide assignment operators](https://github.com/Krishna-13-cyber/simpPRU/wiki#3-add-support-for-add-subtract-multiple-and-divide-assignment-operators)
    * [Add support for bitshift assignment operators and bitwise assignment AND OR operators](https://github.com/Krishna-13-cyber/simpPRU/wiki#4-add-support-for-bitshift-assignment-operators-and-bitwise-assignment-AND-OR-operators)
    * [Improved error handling by adding column number for precise error location](https://github.com/Krishna-13-cyber/simpPRU/wiki#5-improved-error-handling-by-adding-column-number-for-precise-error-location)
    * [Add support of compiler flags in simpPRU](https://github.com/Krishna-13-cyber/simpPRU/wiki#6-add-support-of-compiler-flags-in-simpPRU)
    * [Add support for conditional operators](https://github.com/Krishna-13-cyber/simpPRU/wiki#7-add-support-for-conditional-operators)
    * [Add support for unary increment and decrement operators](https://github.com/Krishna-13-cyber/simpPRU/wiki#8-add-support-for-unary-increment-and-decrement-operators)
    * [Add support for calling return statements anywhere inside function](https://github.com/Krishna-13-cyber/simpPRU/wiki#9-add-support-for-calling-return-statements-anywhere-inside-function)
    * [Add simpPRU documentation in beagleboard docs](https://github.com/Krishna-13-cyber/simpPRU/wiki#10-add-simpPRU-documentation-in-beagleboard-docs) 
    * [Resolved a minor design bug in lexer for hexadecimal calculations](https://github.com/Krishna-13-cyber/simpPRU/wiki#11-resolved-a-minor-design-bug-in-lexer-for-hexadecimal-calculations) 
    * [Add quit-button feature in the simppru-console](https://github.com/Krishna-13-cyber/simpPRU/wiki#12-add-quit-button-feature-in-the-simppru-console)
* [Things to be implemented in the future](https://github.com/Krishna-13-cyber/simpPRU/wiki#things-to-be-implemented-in-the-future)
* [Conclusion](https://github.com/Krishna-13-cyber/simpPRU/wiki#conclusion)
* [Resources](https://github.com/Krishna-13-cyber/simpPRU/wiki#resources)

## What is the PRU?
Texas Instruments’ Sitara AM335x and AM5729 processors are built of several CPUs, including two programmable real-time units (PRUs). These are 200MHz 32-bit microcontroller CPUs with a zero-depth pipeline and single-cycle access to a collection of pins and peripherals optimized for implementing software-defined peripherals. The PRUs don’t have pre-defined tasks in the system and are free from the Linux scheduler, so they are ideal for predictable low-latency tasks, a must-have feature for building quadcopters, 3D printers and balancing robots, just to name a few.

## What is simpPRU?
Developed during GSoC 2020, simpPRU is an intuitive, statically typed and compiled language that transpiles down to PRU C and is then compiled using pru-gcc. It aims to make programming the PRU easier and more beginner friendly by including PRU specific features and offering a one command workflow.

## Brief Overview of Technical Stack of simpPRU
* simpPRU uses flex to generate the lexer and bison to generate the parser.
* A custom code printer was written to convert the generated AST into PRU C, which is compiled into machine code by pru-gcc.
* For communication between the PRU and the host CPU, functions are provided to send and receive messages through rpmsg.
* It exposes access to the GPIO pins of the device by providing digital_write and digital_read functions.

## Contributions
This is the list of contributions according to the pull requests I have sent:
### 1. [Add the exit codes to python testsuite](https://github.com/VedantParanjape/simpPRU/pull/38)
Merged
#### Things Added
* To show the failing testcases, exit codes were added to the python test script which results in fail of build if there is some bug/errors in a given testcase.
#### Comments
* The python testsuite had been added to GitHub Actions by Vedant Paranjape with updation in the build process.
* The problem which occurred was even if there were failing testcases the build gets passed,therefore a exit code was needed to depict the failing testcases.
### 2. [Add auto toggle status button for the current status of PRU](https://github.com/VedantParanjape/simpPRU/pull/37)
Merged
#### Things Added
* This is an auto toggle button which shows the status of PRU's whether they are running or offline.
#### Comments
* This is a button which just displays the status of the PRU's and it does not need a manual click or interference.
* The green and red highlights show whether the PRU's are on or off respectively.
#### Sneak peak of console
 ![PRU-STATUS](https://github.com/Krishna-13-cyber/simpPRU/blob/pru-status/docs/usage/images/pru_status.png)
### 3. [Add support for add subtract multiple and divide assignment operators](https://github.com/VedantParanjape/simpPRU/pull/42)
Pull Request is open as of Sept 8,2022
#### Things Added
* This adds support for add, subtract, multiple, divide assignment operators in simpPRU making it further comfortable for users for easier programming.
#### Comments
* These are really useful in looping structures and storing values after some calculations.
### 4. [Add support for bitshift assignment operators and bitwise assignment AND OR operators](https://github.com/VedantParanjape/simpPRU/pull/47)
Pull Request is open as of Sept 8,2022
#### Things Added
* This adds support for bitshift assignment operators and bitwise assignment AND,OR operators in simpPRU making it further comfortable for users for easier programming.
#### Comments
* These are really useful in looping structures and storing values after some calculations.
### 5. [Improved error handling by adding column number for precise error location](https://github.com/VedantParanjape/simpPRU/pull/48)
Merged
#### Things Added
* This improves error handling by providing column number of the error location for precise error detection.
* The error message is displayed in the standard console if there is an error found.
![](https://github.com/Krishna-13-cyber/simpPRU/blob/Documentation/docs/usage/images/column.png)
### 6. [Add support of compiler flags in simpPRU](https://github.com/VedantParanjape/simpPRU/pull/44)
Pull Request is open as of Sept 8,2022
#### Things Added
* The support for compiler flags has been added in simpPRU, currently support for -O1,-O2,-O3 has been inducted into simpPRU.
### 7. [Add support for conditional operators](https://github.com/VedantParanjape/simpPRU/pull/50)
Pull Request is open as of Sept 8,2022
#### Things Added
* The support for conditional operators has been added in simpPRU.
#### Comments
* The conditional operators comes into picture when there is a single condition and happening is either of the true or false block.
### 8. [Add support for unary increment and decrement operators](https://github.com/VedantParanjape/simpPRU/pull/49)
Pull Request is open as of Sept 8,2022
#### Things Added
* This adds the support of unary increment and decrement operators in simpPRU making it further comfortable for users for easier programming.
#### Comments
* These are really useful in looping structures and especially as counters.
### 9. [Add support for return statements anywhere inside function](https://github.com/VedantParanjape/simpPRU/pull/45)
Pull Request is open as of Sept 8,2022
#### Things Added
* This adds the support in which the return statements can be called anywhere inside the function body.
#### Comments
* Previously before the revision of return statements, these were just called at the end of function and not anywhere else.
* With this revision of support for return statements, it cannot be called anywhere outside the function body and only inside the function body.
* Multiple return statements can be added inside conditional block and looping structures.
### 10. [Add simpPRU documentation in BeagleBoard docs](https://git.beagleboard.org/docs/docs.beagleboard.io/-/commit/29f255962f106a8cbebd90a629db3a03ec485459)
Pull Request is open as of Sept 8,2022
#### Things Added
* This adds the simpPRU Documenatation to the Official Beagleboard Documentation.
### 11. [Resolved a minor design bug in lexer for hexadecimal calculations](https://github.com/VedantParanjape/simpPRU/pull/43)
Merged
#### Things Added
* This was a minor fix for the hexadecimal computations in which we have replaced strtol() function with strtoll() as long long int strtoll() gives an edge over long int strtol() as it gives range of -2^63 to 2^63 – 1 over -2^31 to 2^31 – 1.
#### Comments
* Before this revision the testcases for hexadecimal computations were failing with an overflow and shows different output for arm and x86.
### 12. [Add quit-button feature in the simppru-console](https://github.com/VedantParanjape/simpPRU/pull/53)
Pull Request is open as of Sept 8,2022
#### Things Added 
* This is a quit button feature which has been added in the simppru-console for exiting the console.
#### Comments
* Previously for exiting the console (control + C) was being used, this can be a good alternative for it.
* This needs some more testing and will be updated soon.
![](https://raw.githubusercontent.com/Krishna-13-cyber/simpPRU/Documentation/docs/usage/images/quit.png)
## Conclusion

All the goals that were originally proposed have been completed to the best of my abilities (many of them have not been merged yet).I will be working on improving these things after suggestion in the upcoming weeks to make simpPRU into a more complete platform.

I am extremely grateful to my mentors Vedant, Archisman and Pratim for their constant help and support in the last two months,many thanks to Vedant (creater and maintainer of simpPRU) for providing help and reviewing the code even in his busy schedule,special thanks to Shreyas for guiding me during the initial weeks of pre-GSoC period with hardware and Deepak too for helping me with all the logistics.The journey has been quite full of learning and experiencing new techstack.I thank all the Beagleboard.Org members for giving me this great opportunity to work with such an evergreen and interesting community.Finally thanking our org-admins Cathy and Jason for assisting us throughout the GSoC period with all the logistics and help we needed.

I am also thankful to Google for providing me the opportunity to work on this project during the summer, which helped me learn a lot and will also surely help in my career in the future.

## Things to be implemented in the future

There are a few things that would be nice to have in simpPRU and things I would like to implement after GSoC:
- support for using PWM using eCAP module: analog_write() and analog_read() functions
- support for AI-64, Blue in simpPRU
## Resources

* Share internet between laptop and BeagleBoards: <https://gist.github.com/pdp7/d2711b5ff1fbb000240bd8337b859412>
* Tutorial for writing a simple compiler from scratch: [Writing a simple compiler on my own](https://steemit.com/utopian-io/@drifter1/writing-a-simple-compiler-on-my-own-generating-code-for-assignments-part-1)
* Tutorial for Flex and Bison: https://aquamentus.com/flex_bison.html
* Tutorial for AST's: https://medium.com/basecs/leveling-up-ones-parsing-game-with-asts-d7a6fc2400ff