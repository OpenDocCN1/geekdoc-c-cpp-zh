```
9 // Get the ID of the process
10 int myID=MPI::COMM_WORLD.Get_rank();
11
12 if(argc < 2){
13 // Only the first process prints the output message
14 if(myID){
15 std::cout << "ERROR: The syntax of the program is
16 /ping-pong num_ping-pong" << std::endl;
17 MPI::COMM_WORLD.Abort(1);
18 }
19
20 int num_ping_pong = atoi(argv[1]);
21 int ping_pong_count = 0;
22 int next_id = myID+1; prev_id=myID-1;
23 if(next_id == numP)
24 next_id = 0;
25
26 if(prev_id < 0)
27 prev_id = numP-1;
28 while(ping_pong_count < num_ping_pong(){
29 ping_pong_count++;
30
31 // Send the ping
32 MPI::COMM_WORLD.Send(&ping_pong_count,1,MPI::INT,next_id,0);
33
34 // Wait and receive the ping
35 MPI::COMM_WORLD.Recv(&ping_pong_count,1,MPI::INT,prev_id,0);
36
37 // Send the pong
38 MPI::COMM_WORLD.Send(&ping_pong_count,1,MPI::INT,prev_id,0);
39
40 // Wait and receive the pong
41 MPI::COMM_WORLD.Recv(&ping_pong_count,1,MPI::INT,next_id,0);
42
43 // Terminate MPI
44 MPI::Finalize();
```

# Listing 9.5: Simulation of ping-pong on a ring of processes with blocking communication.

Unfortunately, this code generates a circular chain of Send() calls. Surprisingly, the above listed code will actually not deadlock in many scenarios. As stated before, although Send() is a blocking call, the MPI specification states that this routine blocks until the send buffer can be reclaimed, i.e., when the network can buffer the message. If the messages eventually cannot be buffered by the network, they will block until a matching receive has been posted. In our case, messages are small enough such that almost all networks will be able to buffer them. However, what would happen if the messages were larger and could not be buffered by the network? In general, as the characteristics of the networks might be very different, it is not a good practice to rely on the buffer capacity. One solution to prevent unexpected deadlocks is the use of nonblocking communication calls: