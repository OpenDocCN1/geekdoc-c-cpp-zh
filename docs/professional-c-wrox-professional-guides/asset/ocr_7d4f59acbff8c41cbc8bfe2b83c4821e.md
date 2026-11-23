```
throw bad_alloc();
}
for (i = 0; i < mWidth; i++) {
    for (int j = 0; j < mHeight; j++) {
        mCells[i][j] = src.mCells[i][j];
    }
}

void GameBoard::setPieceAt(int x, int y, const GamePiece& inElem)
throw(out_of_range)
{
    // Check for out of range arguments
    if (x < 0)
        throw out_of_range("GameBoard::setPieceAt: x-coord negative");
    if (x >= mWidth)
        throw out_of_range("GameBoard::setPieceAt: x-coord beyond width");
    if (y < 0)
        throw out_of_range("GameBoard::setPieceAt: y-coord negative");
    if (y >= mHeight)
        throw out_of_range("GameBoard::setPieceAt: y-coord beyond height");

    mCells[x][y] = inElem;
}
```

*Code snippet from GameBoard/GameBoard.cpp*

# SUMMARY

This chapter described the issues related to error handling in C++ programs, and emphasized that you must design and code your programs with an error-handling plan. By reading this chapter, you learned the details of C++ exceptions syntax and behavior. The chapter also covered some of the areas in which error handling plays a large role, including I/O streams, memory allocation, constructors, and destructors. Finally, you saw an example of error handling in a GameBoard class.

Classes and functionality of the C++ standard library have already been used extensively throughout this book, so it's time to go deeper in on that subject. The next few chapters start delving into the C++ standard library.