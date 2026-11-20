```
if(strcmp(game[r][c]," ")== 0)
{
temp = game[r][c];
game[r][c] = game[r][c - 1];
game[r][c - 1] = temp;
moves++; //Calculate number of moves
c = c - 1;
clearviewport(); //Clear the previous contents
}
break;
} //end of if
} //end of while
} //end of main()

//A function to create the boundaries and task bars
void interface()
{
//Draw the border around the screen using rectangles
setcolor(getmaxcolor()); //set the color for upper outer rectangle
//Draw outer rectangle
rectangle(0, 0, getmaxx(), getmaxy());
setcolor(LIGHTBLUE);
rectangle(1, 1, getmaxx() - 1, getmaxy() - 1); //draw inner
//rectangle
rectangle(2, 2, getmaxx() - 2, getmaxy() - 2); //draw inner
//rectangle
rectangle(3, 3, getmaxx() - 3, getmaxy() - 3); //draw inner
//rectangle
rectangle(4, 4, getmaxx() - 4, getmaxy() - 4); //draw inner
//rectangle
rectangle(5, 5, getmaxx() - 5, getmaxy() - 5); //draw inner
//rectangle
rectangle(6, 6, getmaxx() - 6, getmaxy() - 6); //draw inner
//rectangle
rectangle(7, 7, getmaxx() - 7, getmaxy() - 7); //draw inner
//rectangle
```