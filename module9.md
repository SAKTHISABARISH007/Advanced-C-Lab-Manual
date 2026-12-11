## EXP NO:11 C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY.

## Aim:
To write a C program to display stack elements using an array.
## Algorithm:
1.	Include Necessary Header Files
2.	Declare Global Variables
3.	Define the Display Function
4.	Main Function (or Other Relevant Code)
5.	Initialize the stack and top as needed.
6.	Perform stack operations (push, pop, etc.).
7.	Use the display function to visualize the stack's contents
 
## Program:
```

#include <stdio.h>

int stack[100];
int top = -1;

void push(int value)
{
    top++;
    stack[top] = value;
}

void pop()
{
    if(top == -1)
    {
        printf("Stack is empty\n");
    }
    else
    {
        printf("Deleted element: %d\n", stack[top]);
        top--;
    }
}

void display()
{
    int i;

    if(top == -1)
    {
        printf("Stack is empty");
    }
    else
    {
        printf("Stack elements are:\n");

        for(i = top; i >= 0; i--)
        {
            printf("%d\n", stack[i]);
        }
    }
}

int main()
{
    int n, i, value;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter stack elements:\n");

    for(i = 0; i < n; i++)
    {
        scanf("%d", &value);
        push(value);
    }

    display();

    return 0;
}

```

## Output:

<img width="467" height="463" alt="image" src="https://github.com/user-attachments/assets/fb61627d-74ab-4066-b371-945e21c4c1c8" />




## Result:
Thus, the program to display stack elements using an array is verified successfully.
 

## EXP NO:12  PROGRAM TO PUSH THE GIVEN ELEMENT IN TO A STACK USING ARRAY.
## Aim:
To create a C program to push the given element in to a stack using array.
## Algorithm:
1.	Declare global variables for the stack size, top index, and the stack itself.
2.	Define the push function to add a floating-point number to the stack.
3.	Initialize the stack size, top index, and the stack itself.
4.	Call the push function as needed.
 
## Program:
```

#include <stdio.h>

#define size 10

float stack[size];
int top = -1;

void push(float value)
{
    if(top == size - 1)
    {
        printf("Stack Overflow\n");
    }
    else
    {
        top++;
        stack[top] = value;
        printf("Element pushed successfully\n");
    }
}

int main()
{
    float value;

    printf("Enter element to push: ");
    scanf("%f", &value);

    push(value);

    printf("Stack elements:\n");

    for(int i = top; i >= 0; i--)
    {
        printf("%.2f\n", stack[i]);
    }

    return 0;
}

```

## Output:

<img width="432" height="205" alt="image" src="https://github.com/user-attachments/assets/6bd4f7f1-bfe4-4b82-a888-a93bd81f65c5" />





## Result:
Thus, the program to push the given element in to a stack using array is verified successfully


 
## EXP NO:13 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY.
## Aim:
To write a C program to display queue elements using array

## Algorithm:
1.	Declare global variables for the queue, rear, front, and iteration.
2.	Define the display function to print the elements of the queue.
3.	Initialize the queue, rear, and front as needed.
4.	Call the display function and perform other queue operations as needed.
 
## Program:

```

#include <stdio.h>

#define size 10

int queue[size];
int front = -1, rear = -1;

void enqueue(int value)
{
    if(rear == size - 1)
    {
        printf("Queue is full\n");
    }
    else
    {
        if(front == -1)
            front = 0;

        rear++;
        queue[rear] = value;
    }
}

void display()
{
    int i;

    if(front == -1)
    {
        printf("Queue is empty");
    }
    else
    {
        printf("Queue elements are:\n");

        for(i = front; i <= rear; i++)
        {
            printf("%d\n", queue[i]);
        }
    }
}

int main()
{
    int n, i, value;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter queue elements:\n");

    for(i = 0; i < n; i++)
    {
        scanf("%d", &value);
        enqueue(value);
    }

    display();

    return 0;
}

```

## Output:

<img width="370" height="392" alt="image" src="https://github.com/user-attachments/assets/c64092a7-1cdc-43bf-8b61-2d44305c4ca9" />



## Result:
Thus, the program to display queue elements using array is verified successfully.


 
## EXP NO:14 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY.
## Aim:
To write a C program to insert elements in queue using array.

## Algorithm:
1.	Declare global variables for the size, rear, front, and the queue itself.
2.	Define the enqueue function to add a float to the queue.
3.	Initialize the rear, front, and size of the queue as needed.
4.	Call the enqueue function as needed.

## Program:

```

#include <stdio.h>

#define size 10

float queue[size];
int front = -1, rear = -1;

void enqueue(float value)
{
    if(rear == size - 1)
    {
        printf("Queue Overflow\n");
    }
    else
    {
        if(front == -1)
        {
            front = 0;
        }

        rear++;
        queue[rear] = value;

        printf("Element inserted successfully\n");
    }
}

int main()
{
    float value;

    printf("Enter element to insert: ");
    scanf("%f", &value);

    enqueue(value);

    printf("Queue elements:\n");

    for(int i = front; i <= rear; i++)
    {
        printf("%.2f\n", queue[i]);
    }

    return 0;
}

```

## Output:
<img width="517" height="216" alt="image" src="https://github.com/user-attachments/assets/9f1805b1-f3c8-4f73-bf8a-bd9d247639bb" />


## Result:
Thus, the program to insert elements in queue using array is verified successfully.



 
## EXP NO:15 C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY



## Aim:

To create a function in C that deletes an element from a queue implemented using an array.

## Algorithm:

1.	Check if the Queue is Empty
o	If the front pointer is -1, it means the queue is empty, and there are no elements to delete. Print a message indicating that the queue is empty.
2.	Delete the Front Element
o	If the queue is not empty, the element at the front index is deleted.
o	Increment the front pointer by 1 to remove the element and point to the next element in the queue.
3.	Check if the Queue Becomes Empty After Deletion:
o	After deletion, check if the front pointer has passed the rear pointer (front > rear). If this is true, reset both front and rear to -1, indicating that the queue is now empty.
4.	End the Function.



## Program:

```

#include <stdio.h>

#define size 10

int queue[size];
int front = -1, rear = -1;

void enqueue(int value)
{
    if(rear == size - 1)
    {
        printf("Queue is full\n");
    }
    else
    {
        if(front == -1)
            front = 0;

        rear++;
        queue[rear] = value;
    }
}

void dequeue()
{
    if(front == -1)
    {
        printf("Queue is empty\n");
    }
    else
    {
        printf("Deleted element: %d\n", queue[front]);

        front++;

        if(front > rear)
        {
            front = -1;
            rear = -1;
        }
    }
}

void display()
{
    int i;

    if(front == -1)
    {
        printf("Queue is empty\n");
    }
    else
    {
        printf("Queue elements are:\n");

        for(i = front; i <= rear; i++)
        {
            printf("%d\n", queue[i]);
        }
    }
}

int main()
{
    int n, i, value;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter queue elements:\n");

    for(i = 0; i < n; i++)
    {
        scanf("%d", &value);
        enqueue(value);
    }

    dequeue();

    display();

    return 0;
}

```

## Output:

<img width="385" height="452" alt="image" src="https://github.com/user-attachments/assets/6e532485-66e7-46ca-a21b-aebdf4d0b918" />



## Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
