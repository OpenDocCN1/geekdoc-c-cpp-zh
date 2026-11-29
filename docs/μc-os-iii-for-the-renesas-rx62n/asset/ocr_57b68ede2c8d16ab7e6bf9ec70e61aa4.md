F9-18(2) The application requests a buffer from the audio manager by calling AudioBuf_Get(). If a buffer is available, then the audio buffer signal is consumed (the semaphore is decremented). The audio manager obtains the audio buffer from the free audio buffer pool.

F9-18(3) The application must set the audio stream volume by calling AudioStream_VolSet() at least once after the audio stream module has been initialized. Otherwise, the audio stream volume would remain zero.

F9-18(4) The application starts filling the buffer with audio samples. When the buffer is full, it is sent to the audio manager to get processed by the hardware. AudioBuf_Enqueue() queues the buffer into the audio manager buffer queue. If the number of elements in the audio buffer queue has reached the minimum buffering threshold, the Data Transfer Controller (DTC) is initialized to copy the buffer data to the MTU Channel 8 (MTU8) without requiring CPU intervention.

F9-18(5) After the buffer is transmitted to the MTU8, a DTC transfer complete interrupt is generated for the MTU9 source.

F9-18(6) The audio callback function (called from the MTU9 interrupt vector) returns the processed audio buffer to the pool of free audio buffers.

F9-18(7) Another DTC transfer is initiated if another buffer is available in the audio buffer queue.

F9-18(8) The audio callback function signals the 'Audio Buffer Signal' semaphore indicating that a buffer has been returned to the free audio buffer pool. If the application is waiting for a buffer, this action resumes execution of that application.

F9-18(9) The application closes the audio stream by calling AudioStream_Close(). If there are still buffers in the audio buffer queue, the audio stream is not closed directly. It rather enters a "closing" state and waits on the 'Stream Close Signal' semaphore. Otherwise, it enters the "closed" state and returns to the application.