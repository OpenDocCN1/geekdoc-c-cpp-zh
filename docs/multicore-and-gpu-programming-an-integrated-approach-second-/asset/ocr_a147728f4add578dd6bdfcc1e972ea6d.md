```
for (j = 0; j < sizeof(plaintext); j++)
{
    int c = getchar();
    if (c == EOF)
    break;
    plaintext[j] = c;
}

if (j == 0)
break;

for (; j < sizeof(plaintext); j++) // replace any missing data <-
plaintext[j] = ' ';

rijndaelEncrypt(rk, rounds, plaintext, ciphertext); // encrypt <-
plaintext block

if (fwrite(ciphertext, sizeof(ciphertext), 1, output) != 1)
{
    fclose(output);
    fputs("File write error", stderr);
    return 1;
}

fclose(output);
}
```

In the following paragraphs we describe three AES implementations: two stand-alone and one cluster-based. The compilation of the sources can be done via the provided makefile in the AES_MPI directory. The details of how the makefile is put together can be found in Appendix E.3. Also, a short description of the files used in the following sections and the dependencies between them are shown in Fig. 6.38.

# 6.15.2.1 Version #1: The case of a stand-alone GPU machine

Our ultimate goal is the development of a solution capable of utilizing a cluster of GPUs for AES encryption. This can be a tall order however, as the detection of bugs can become a daunting task. For this reason, we set as our first stepping stone the development of a stand-alone GPU solution. A working CUDA program subsequently allows us to narrow down any required debugging efforts on the MPI-side only.

The characteristics identified in the previous section allow us to develop a CUDA solution that minimizes access to global memory for the input and output data and maximizes the memory subsystem throughput by using cached constant memory and registers.

The primary components of the kernel solution, as shown in Listing 6.52, are:

+   • Constant memory is utilized for holding the tables that are used for speeding up the encoding and decoding processes. The total constant memory requirements sum up to a little over 10 KiB if one factors in the ten 1-KiB tables and the memory where the expanded encryption/decryption key is stored (array defined