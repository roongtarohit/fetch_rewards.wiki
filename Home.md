# Code

## Algorithm

1. Storing the frequency of characters in the array. This task will require to traverse the string once. 
2. Sorting the frequency array.
3. Checking the differences between the consecutive pairs. Difference should be one.

## Analysis

### Time complexity

The time complexity is O(n) where n is the length of the string. The time complexity for step 1 would be O(n). The time complexity for the remaining steps (step 2 and step 3) is constant because the size of the array is fixed (26 - number of alphabets). Therefore time required to sort and traverse the frequency array is constant.

### Space complexity

The space complexity is O(1) as the algorithm uses only a fixed size array.

## Testing

Test cases are required to check the behaviour of the application. Test units checks the algorithm logic and api calls (Controller). 
Used JUnit and Spring testing framework.