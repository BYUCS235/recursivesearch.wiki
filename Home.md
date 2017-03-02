Welcome to the recursivesearch wiki!
In this learning activity, we will gain experience with searching for values recursively.  To start with, lets create a vector of random integers that we can search through for particular values.

`
#include <iostream>
#include <vector>
#include <stdlib.h>
using namespace std;

int main()
{
  vector <int> myvec;
  
  int vecsize;
  cin >> vecsize;
  // Initialize the vector with random values
  for(int i = 0; i < vecsize; i++) {
    int nextval = rand() % vecsize;
    myvec.push_back(nextval);
  }
  // Print out the vector values
  for(auto val : myvec) {
    cout << val<< " ";
  }
  cout << endl;
}
`