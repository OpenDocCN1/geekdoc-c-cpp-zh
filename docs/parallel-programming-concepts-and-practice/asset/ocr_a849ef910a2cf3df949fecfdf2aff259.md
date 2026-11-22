```
#include <upcxx.h>
int main (int argc, char *argv[]){
// Initialize UPC++
upcxx::init(argc, &argv);

int numT = upcxx::ranks();
int myid = upcxx::myrank();
if (argc < 4) {
// Only the first process prints the output message
if(!MYTHREAD){
std::cout << "ERROR: The syntax of the program is ./mandel
rows cols maxIter" << std::endl;
}
exit(1);
}

int rows = atoi(argv[1]);
int cols = atoi(argv[2]);
int maxIter = atoi(argv[3]);
if(rows < 0){
// Only the first process prints the output message
if(!myid){
std::cout << "ERROR: 'rows' must be higher than 0"
exit(1);
}
if(cols < 0){
// Only the first process prints the output message
if(!myid){
std::cout << "ERROR: 'cols' must be higher than 0"
<< std::endl;
exit(1);
}
if(maxIter < 0){
// Only the first process prints the output message
if(!myid){
std::cout << "ERROR: 'maxIter' must be higher than 0"
<< std::endl;
exit(1);
}
if(row%numT){
// Only the first process prints the output message
if(!myid){
std::cout << "ERROR: 'n' must multiple of the number of
processes" << std::endl;
```