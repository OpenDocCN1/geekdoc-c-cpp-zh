![](bbox=[0.11, 0.1, 0.88, 0.28])

Fig. 1. A detecting system architecture of heap-spraying.

# 3.2 Data Processor

Data Processor contains two modules which are Token Extractor and Unique-Token Counter. Token Extractor focus on translating between instructions and symbols as well as generating TokenSequence files. UniqueToken Counter records and counts times of unique tokens in order to prepare the requirements of the next module. Data Processor leverages Token Extractor gives a symbol for each unique token and build an Instruction Table. Then, a JavaScript log file were extract to be a TokenSequence as well as convert to a sequence of symbols. UniqueToken Counter records each unique token and counts their times from TokenSequence.

# 3.3 MinLength Sequence Extractor

MinLength Sequence Extractor has 4 steps. First, it combines two tokens if their times greater than average times of all tokens in a TokenSequence. A sequence is created needs at the least two tokens, MinLength Sequence Extractor chooses the minimal number equal 2 to be the base and combine them. Second, MinLength Sequence Extractor removes some noises tokens which is not a pair token. Third, MinLength Sequence Extractor finds out the first one pair token which means it may be the first one token of a first one MinLength Sequence. Then the system extracts 3 continue pairs token to be a baseToken and add to MinLength Sequence. Fourth, MinLength Sequence Extractor starts to compare next 3 tokens. If they are the same, the system stops adding tokens to minimal length sequence because we use the method which can help us to identify the minimal length sequence is the end. After we got the minimal length sequence, we will check the appearance times of next token of minimal length sequence whether is more than average times. If the next token is more than average times, we add the next token into the minimal length sequence. The mechanism considers the minimal length sequence is odd number.