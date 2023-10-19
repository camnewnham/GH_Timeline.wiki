## Ripple
Formula to perform a ripple animation. Fancy effect for showing parts animating in to place all at once rather than one by one.

### Formula 
`Min(1,Max(0,(a*v-a)+t*(a+1)))`

### Arguments
`a = amount of overlap, number`

`v = value (0-1), number[]`

`t = time (0-1), number`

When `a` is low, many things will animate at once.

When `a` is high (in this example, 5) the number of things moving at once will be reduced.

### Usage
![ripple](https://github.com/camnewnham/Timeline/assets/19278856/0662bb86-5cda-407f-8041-8947227cf93d)

![image](https://github.com/camnewnham/Timeline/assets/19278856/48c59ed0-f37d-4ed5-a459-bc0015de1c0d)
