UMKC CS5542 Lab 1

Objective:

Our goal was to take a four column output of movie rankings submitted by users and using spark pull out users that had ranked 20 or more movies.

Input:

Input was in the form of a tab separated file with four integer columns representing, from left to right, UserId, MovieId, Rating, and Timestamp.

210	40	3	891035994

224	29	3	888104457

303	785	3	879485318

122	387	5	879270459

194	274	2	879539794

Sample Input

Output:

Output was a coalesced grouping of two integers, the first being the user id, and the second being how many movies that user had ranked. The output was not sorted, as the input was unsorted and no sorting was required.

(778,65)

(454,236)

(772,33)

(324,66)

(180,63)

(320,154)

Sample output

Code:

Since the input file was rigidly structured we were able to create an object representing each row of the file. 