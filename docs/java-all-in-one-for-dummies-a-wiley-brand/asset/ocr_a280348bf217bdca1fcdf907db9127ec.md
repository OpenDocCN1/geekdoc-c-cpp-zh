-> 33 The getQuote method returns a sentence randomly selected from the array list. Math.random is used to calculate the random number II. (For more information about Math.random, refer to Book II, Chapter 3.)

# The BartServer program

The BartServer program is the program you run on a server computer to provide randomly selected backboard sentences for clients that want them. This program is shown in Listing 2-3.

# Listing 2-3: The BartServer Program

```
import java.net.*;
import java.util.*;
import java.io.*;

public class BartServer
{
    public static void main(String[] args)
    {
        int port = 1234;
        BartQuote bart = new BartQuote();
        try
        {
            System.out.println("BartServer 1.0");
            System.out.println("Listening on port " + port);
            ServerSocket ss;
            ss = new ServerSocket(port);
            Socket s;
            s = ss.accept();

            String client;
            client = s.getInetAddress().toString();
            System.out.println("Connected to " + client);

            Scanner in;
            in = new Scanner(s.getInputStream());
            PrintWriter out;
            out = new PrintWriter(s.getOutputStream(),
                    true);

            out.println("Welcome to BartServer 1.0");
            out.println("Enter GET to get a quote "
                    + "or BYE to exit.");

            while (true)
            {

```