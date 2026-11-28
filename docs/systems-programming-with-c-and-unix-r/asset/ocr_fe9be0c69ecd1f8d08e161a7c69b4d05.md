```
```c
my_addr.sin_family = AF_INET; /* address family */
my_addr.sin_addr.s_addr = htonl(INADDR_ANY); /* current IP */
my_addr.sin_port = htons((unsigned short)LISTEN_PORT);
/* bind socket to the local address */
i=bind(sock_recv, (struct sockaddr *) &my_addr, sizeof (my_addr));
if (i < 0)
{
    printf("bind() failed\n");
    exit(0);
}

/* listen ... */
while (1)
{
    do
    {
        FD_ZERO(&readfds); /* zero out socket set */
        FD_SET(sock_recv,&readfds); /* add socket to listen to */
        select_ret=select(sock_recv+1,&readfds,NULL,NULL,&timeout);
        if (select_ret > 0) /* anything arriving on any socket? */
        {
            incoming_len=sizeof(remote_addr); /* who sent to us? */
            recv_msg_size=recvfrom(sock_recv, buf, BUF_SIZE,0,
                (struct sockaddr *)&remote_addr,&incoming_len);
            if (recv_msg_size > 0) /* what was sent? */
            {
                buf[recv_msg_size]='\0';
                printf("From %s received: %s\n",
                    inet_ntoa(remote_addr.sin_addr),buf);
            }
        }
    } while (select_ret > 0);
    if (strcmp(buf,"shutdown") == 0)
        break;
}

close(sock_recv);
}```
```