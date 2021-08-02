### Insertion Sort
>Note that the array index starts from 0   
Running time: Best O(n) already sorted , Worst O(n^2) sorted in reverse order.   
Space: O(n)   
Stable: Stable 
```
int arr[] = {/*the numbers have to be sorted*/};
for(int j = 1; j < size; j++){
   int key = arr[j];
   int i = j - 1;
   while(i >= 0 && arr[i] > key){
       arr[i+1] = arr[i];
       i = i - 1;
   }
   arr[i+1] = key;
}
```

## Merge sorting
merge sorting is<br> known as
```
//code is here
```
<code>
//this is code
</code>