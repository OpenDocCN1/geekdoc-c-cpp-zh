itr[1, 2, 3, 4, 5, 6, 7, 8, 9] = [1 1 2 2 3 1 5 2 3]

Loop 2 continues if j < nz, otherwise l = l + 1 and Loop 1 continues (Note: j = 10; nz = 15 therefore we are still in Loop 2: iter = 1 and i = 3 and previous conditions hold and l = l + 1 = 2)

nn = 2^(l-1) = 4; n1 = 2^i = 8; nz = 2^(l+1) - l = 15; j = n1 = 8

jj = itr[nn + l] = itr[4 + 1] = itr[5] = 3;

xx = itree [iter][jj] = itree [1][3] = 1415

itr[10] = itree[iter][jj]/100 - 10 = itree[1][3]/100 - 10 = (1415/100) - 10 = 4

iz = itree[iter][jj]/100 = itree[1][2]/100 = (1415/100) = 14

itr[11] = xx - 100 * iz - 10 = 1415 - 100 * 14 - 10 = 5

j = j + 2 = 12

itr[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11] = [1 1 2 2 3 1 5 2 3 4 5]

(Note: j = 10; nz = 15 therefore we are still in Loop 2: iter = 1 and i = 3 and previous conditions hold and l = l + 1 = 2)

nn = 2^(l-1) = 4; n1 = 2^i = 8; nz = 2^(l+1) - l = 15; j = n1 = 8

jj = itr[nn + l] = itr[4 + 2] = itr[6] = 1;

xx = itree [iter][jj] = itree [1][1] = 1314

itr[12] = itree[iter][jj]/100 - 10 = itree[1][1]/100 - 10 = (1314/100) - 10 = 3

iz = itree[iter][jj]/100 = itree[1][1]/100 = (1314/100) = 13

itr[13] = xx - 100 * iz - 10 = 1314 - 100 * 13 - 10 = 4

j = j + 2 = 14

itr[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13] = [1 1 2 2 3 1 5 2 3 4 5 3 4]

(Note: j = 14; nz = 15 therefore we are still in Loop 2: iter = 1 and i = 3 and previous conditions hold and l = l + 1 = 3)

nn = 2^(l-1) = 4; n1 = 2^i = 8; nz = 2^(l+1) - l = 15; j = n1 = 8

jj = itr[nn + l] = itr[4 + 3] = itr[7] = 5;

xx = itree [iter][jj] = itree [1][5] = 1215

itr[14] = itree[iter][jj]/100 - 10 = itree[1][5]/100 - 10 = (1215/100) - 10 = 2

iz = itree[iter][jj]/100 = itree[1][1]/100 = (1215/100) = 12

itr[15] = xx - 100 * iz - 10 = 1215 - 100 * 12 - 10 = 5

j = j + 2 = 16

itr[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15] = [1 1 2 2 3 1 5 2 3 4 5 3 4 2 5]