# Listing 2-5 (continued)

```
catch (Exception e)
{
    System.out.println("System exception!");
}
}

class BartThread implements Runnable    ->36
{
    private Socket s;
    private BartQuote bart;

    public BartThread(Socket socket, BartQuote bart)    ->41
    {
        this.s = socket;
        this.bart = bart;
    }

    public void run()    ->47
    {
        String client = s.getInetAddress().toString();
        System.out.println("Connected to " + client);
        try
        {
            Scanner in = new Scanner(s.getInputStream());
            PrintWriter out;
            out = new PrintWriter(s.getOutputStream(),
            true);

            out.println("Welcome to the Bart Server");
            out.println("Enter BYE to exit.");

            while (true)
            {
                String input = in.nextLine();
                if (input.equalsIgnoreCase("bye"))
                    break;
                else if (input.equalsIgnoreCase("get"))
                {
                    out.println(bart.getQuote());
                    System.out.println("Serving " + client);
                }
                else
                    out.println("Huh?");

                out.println("So long, suckers!");
                s.close();
            }
        }
        catch (Exception e)
        {
            e.printStackTrace();
        }
        System.out.println("Closed connection to " + client);
    }
}
```