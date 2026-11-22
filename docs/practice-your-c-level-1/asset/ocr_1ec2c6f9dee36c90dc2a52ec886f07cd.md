# Chapter 17. Random Numbers

The ability to produce random numbers is an important feature in such scenarios as the generation of random data for statistical purposes, for adding randomness to computer games and particularly for cryptographic applications. This chapter presents exercises that ensure your basic ability to use random number generation in C#.

The key class on which exercises are presented in this chapter is the class Random.

| 1. | Initialization of the random number generator
What is the difference between the following two initialization methods for the random number generator?
1. Using a user supplied seed value
2. Using the built-in time-based seed for the generator
In the first case, you use the user supply the seed value. However if you use the same seed value again the random number generator will simply generate the same random value.
In the second case, you are entrusting randomness to the built-in seed generator, which indeed uses the time-honored method of using the system clock as one of the inputs in generating the seed. |
| --- | --- |
| 2. | Using the built-in time-based seed for the random number generator, seed the generator and print out the first 10 numbers returned by the generator.
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Random random01 = new Random();
            for (int count = 0; count < 10; count++)
            {
                int value = random01.Next(); // This is how to get the next random number
                Console.WriteLine("The next random number is {0}", value);
            }
            Console.ReadKey();
        }
    }
} |
| 3. | Using an integer of your choosing, seed the random number generator with it and then print out the first 10 random numbers returned by the random generator. Take record of the numbers.
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int seed = 250;
            Random random01 = new Random(seed);
            for (int count = 0; count < 10; count++)
            {
                int value = random01.Next(); // This is how to get the next random number
                Console.WriteLine("The next random number is {0}", value);
            }
            Console.ReadKey();
        }
    }
} |