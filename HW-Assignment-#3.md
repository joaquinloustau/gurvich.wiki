# Problems from Ch. 7 and Ch. 8

### Problem 7.1, Stephens page 169

    // Use Euclid's algorithm to calculate the GCD.
    // Algorithm explained:  en.wikipedia.org/wiki/Euclidean_algorithm.
    private long GCD(long a, long b)
    {
        a = Math.Abs(a);
        b = Math.Abs(b);
     
        for (; ; )
        {
            long remainder = a % b;
            if (remainder == 0) return b;
            a = b;
            b = remainder;
       };
    }

**Write for People, not Computers**
The real problem is that you’re trying to write comments to explain what the code does and not what it should do. When you tweak the code, you change what it does, so you need to update the comment. That creates a lot of work and that makes programmers reluctant to write comments. If the code is well‐written, the future reader will read the code to see what it actually does. What that person needs is comments to explain what the program is supposed to do. Then debugging becomes an exercise in determining where the program isn’t doing what it’s supposed to be doing.

The problem with the original comments is that they were in no way explanatory of what the code is supposed to do, or why it does it, but instead just repeats what the code does. The code is quite clear and the original comments did not add meaning to it.
***
### Problem 7.2, Stephens page 170
There are two possible reasons one might end up with bad comments like the ones shown in the previous code. First, the programmer may have taken a top-down design to its logical conclusion where the code is described in excruciating detail. That’s good programming practice, but it can result in redundant comments because each comment describes a code statement.

Secondly, this kind of comment sometimes occurs is if the programmer added the comments after writing the code. After the code is written, it’s easy to just say what each line of code does and not why it is doing it. 

It is because of these reasons that Stephens suggests that one way to write comments that explain what the program is supposed to be doing is to write the comments first. That lets you focus on the intent of the code and not get distracted by whatever code is sitting actually there in front of you.

***
### Problem 7.4, Stephens page 170
One evident way to apply offensive programming to the code in Exercise 1 is to add validation code that validates the inputs (a and b) and result, and throws an exception if anything does not occur as planned. 

***
### Problem 7.5, Stephens page 170
One could potentially add error-handling code to the GCD method, but that would not follow best practices. It is preferable for the code calling the GCD method to handle errors rather than for the method itself to do so. The GCD method should be able to output exceptions and pass them to the calling code, which then handles them accordingly. 
***
### Problem 7.7, Stephens page 170

1.	Walk to the parking lot.
2.	Find my car – it is a (insert color) (insert model).
3.	Drive out of the Drollinger parking lot.
4.	Turn right. 
5.	Turn right again – be careful with the speed bump (it is really high).
6.	Exit the back gates.
7.	Drive through Loyola Blvd. until Manchester.
8.	Turn right on Manchester.
9.	Turn left on Lincoln.
10.	Drive into the Ralph’s parking lot (front or back -whichever is available).
11.	Buy groceries.
12.	Put bags in the trunk and drive back to LMU.
13.	Try to find a parking spot in Drollinger, If not successful, look for a spot on P2 of Uhall.
14.	Park the car.
15.	Take the groceries out with you.

Assumptions

a. I have a car, which is not true.  
b. You have a driver license, and follow all traffic rules and regulations including traffic lights.  
c. My car has enough gas to go on a round-trip to Ralph’s.  
d. It is before 11.00 pm –the back gates close at 11:00 pm.  
e. Ralph’s is open.  
f. You have cash, credit or debit to pay for groceries.  

***
### Problem 8.1, Stephens page 199
    private static int gcd(int a, int b) {
     	int t;     
        while(b != 0){  
       	    t = a;         
            a = b;         
            b = t%b;    
        }     
        return a; 
    }


    private static boolean relativelyPrimeController (int a, int b) {     
        return gcd(a,b) == 1; 
    }
    
    For n attempts, where n is the number of times we want to test...

    public class MyAssertEqualsTest {
         int a = Math.floor(Math.random() * 1,000.000)
         int b = Math.floor(Math.random() * 1,000.000)

        public void myTest(){
            assertEquals(isRelativelyPrime(a,b), relativelyPrimeController(a,b);
        }
    }


***
### Problem 8.3, Stephens page 199
I used a black-box test, since Problem 8.1 did not specify how IsRelativelyPrime is implemented, how it works. If one knew how IsRelativelyPrime was implemented, then one could write white-box and grey-box tests for it. 

A exhaustive test could be performed, but with the values ranging from –1,000,000 to 1,000,000, there would be (1,000,000 + 1,000,000 + 1)<sup>2</sup> = 2,000,001<sup>2</sup> different pairs, a number way too large. If we chose a different (smaller) set of values, then an exhaustive test could be performed.

***
### Problem 8.5, Stephens page 199-200
It was interesting to see that the AreRelativelyPrime implementation was very similar to my Java implementation in problem 8.1. My implementation, however, lacked coverage for special cases such as 0, 1 and -1. My initial version didn’t have restrictions on the values a and b , and the method had trouble handling the maximum and minimum possible integer values. That inspired me to restrict the allowed values.
***
### Problem 8.9, Stephens page 200
Exhaustive tests are black-box tests because they don’t rely on knowledge of what happens inside the method they are testing.

***
### Problem 8.11, Stephens page 200
Alice found 5 bugs; Bob 4 and Carmen 5.One can then use each pair of testers to calculate three different Lincoln indexes.

a. Alice & Bob: (5 x 4) / 2 = 10  
b. Alice & Carmen: (5 x 5) / 2 = 12.5  
c. Bob & Carmen: (4 x 5) /1 = 20  

One can now take an average of the three to get a rough estimate of (10 + 12.5 + 20) / 3 ≈ 14 bugs. Alternatively, one could assume the worst and plan for 20 bugs. In either case, one ought to continue to track the number of bugs found, so one can revise the estimate when more information becomes available.

***
### Problem 8.12, Stephens page 200
 If the testers do not find any bugs in common, then the equation for the Lincoln index would imply dividing by 0, giving one an infinite result. What this means is one cannot estimate how many bugs there are.

One can obtain some sort of lower bound for the number of bugs; however, by pretending the testers found 1 bug in common. For example, if the testers found 4 and 7 bugs, respectively, then the lower bound index would be (4 x 7) / 1= 28 bugs.
