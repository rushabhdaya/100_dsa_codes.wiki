#include <iostream>
using namespace std;

int main() {
    
    
    int arr[] = { -1, 2, -3, 4, 5, 6, -7, 8, 9 };
    int n = sizeof(arr) / sizeof(arr[0]);
    int l=0,r=n-1,i,j,temp;
    while(l<=r)
    {
        if(arr[l]<0)
        {
            l++;
        }
        else
        {
            temp=arr[l];
            arr[l]=arr[r];
            arr[r]=temp;
            r--;
        }
    }
    for(i=0;i<n;i++)
    {
        cout<<arr[i]<<" ";
    }
	return 0;
}