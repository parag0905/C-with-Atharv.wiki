#include<iostream>
using namespace std;

int main (){
    int a,b,c;
    
    cout<<"Enter the number : "<<endl;
    cin>>a>>b;
    c=a/b;
    if(b==0){
        cout<<"value is tending to zero/invalid operation ";
        
    }
    else{
        cout<<"valid operation";
    }
    
    cout<<"the denominator is "<<c;
    
  return 0;
}