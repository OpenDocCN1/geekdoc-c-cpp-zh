```
value.t_accum = value.t[0];
for (index.t j = 0; j < cols; j++) {
    value.t_residue = mist[t*cols+j]
        - mist[t*cols+j];
    accum += residue * residue;
}
// write Delta[i,''] = Delta['',i]
all_pair[t*rows+i] =
    all_pair[t*rows+i] = accum;
}
}
};
};
// business as usual
std::vector<std::thread> threads;
for (index.t id = 0; id < num_threads; id++)
    threads.emplace_back(dynamic_block_cyclic);
for (auto& thread : threads)
    thread.join();
}
}
```

Listing 4.16: All-pairs matrix template using a dynamic block-cyclic distribution.

When executed on a dual socket Xeon E5-2683 v4 CPU (2 x 16 physical cores + hyperthreading) using 64 software threads we obtain the following execution times and speedups depending on the chunk size c (averaged over 10 runs). The sequential baseline implementation from the previous subsection took 30 minutes to compute the result. The results for the static block-cyclic distribution are taken from the previous subsection.

| Mode | Chunk size c | 1 | 4 | 16 | 64 | 256 | 1024 |
|---|---|---|---|---|---|---|---|
| Static | Time in s | 44.6 | 45.0 | 45.6 | 49.9 | 57.0 | 78.5 |
| | Speedup | 40.5 | 40.0 | 39.5 | 36.1 | 31.6 | 22.9 |
| Dynamic | Time in s | 43.6 | 43.6 | 43.9 | 46.3 | 53.8 | 77.6 |
| | Speedup | 41.3 | 41.3 | 41.0 | 38.9 | 33.5 | 23.2 |

Obviously, the dynamic assignment of chunks to threads is beneficial for all chunk size configurations. Moreover, we observe again that small chunk sizes are favorable when processing tasks with heavily skewed load distributions.

# 4.5 SIGNALING THREADS WITH CONDITION VARIABLES (PING PONG)

Up to this point, we pursued a race-to-sleep strategy which fully utilizes all spawned threads until completion of their corresponding tasks. Race-to-sleep approaches are typically considered the most