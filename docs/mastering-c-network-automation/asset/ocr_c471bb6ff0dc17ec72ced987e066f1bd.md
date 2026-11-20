```
config.Image = "nginx";
config.Name = "my-nginx-container";
config.PortBindings["80/tcp"].push_back({"0.0.0.0", 8080});
// Create the container
docker::Container container = docker.createContainer(config);
// Start the container
container.start();
// Wait for the container to start up
std::cout << "Waiting for container to start up...\n";
std::this_thread::sleep_for(std::chrono::seconds(5));
// Stop the container
container.stop();
return 0;
}
```

This code snippet creates a Docker container based on the Nginx image, binds port 80 to port 8080 on the host, starts the container, waits for it to start up, and then stops the container.

# Build and Run C++ Project

Once you have written the C++ code to start and stop containers, you need to build the C++ project and run the executable to start and stop containers automatically.

Hence, automating the running of containers with C++ involves using the Docker SDK for C++ to write C++ code that starts and stops containers, and then building and running the C++ project to start and stop containers automatically.