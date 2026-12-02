# Module-12

# Name: Joshna.M
# Reference Number: 212225230118

# EXP NO: 26 – C Program to Display Stack Elements Using Linked List
# Aim
To write a C program to display stack elements using a linked list.

# Algorithm
1. Define a structure Node with data and next pointer.
2. Declare a global pointer head and initialize it to NULL.
3. Define a function display() to display the stack elements.
4. Initialize a pointer p with head.
5. Check whether the stack is empty.
6. Traverse the linked list using a while loop.
7. Print the data of each node.
8. Move to the next node.
9. Stop.
    
# Program
```
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *head = NULL;

void display()
{
    struct Node *p = head;

    if(head == NULL)
    {
        printf("Stack is empty");
        return;
    }

    while(p != NULL)
    {
        printf("%d ", p->data);
        p = p->next;
    }
}

int main()
{
    struct Node *p;

    p = malloc(sizeof(struct Node));
    p->data = 10;
    p->next = head;
    head = p;

    p = malloc(sizeof(struct Node));
    p->data = 20;
    p->next = head;
    head = p;

    p = malloc(sizeof(struct Node));
    p->data = 30;
    p->next = head;
    head = p;

    display();

    return 0;
}
```
# Output
30 20 10

# Result
Thus, the program to display stack elements using linked list is verified successfully.

# EXP NO: 27 – C Program to Pop an Element from the Given Stack Using Linked List
# Aim
To write a C program to pop an element from the given stack using linked list.

# Algorithm
1. Start.
2. Define a structure Node containing data and next pointer.
3. Initialize the head pointer to NULL.
4. Check whether the stack is empty.
5. If head is NULL, print "Stack is empty".
6. Otherwise, store the head node in a temporary pointer.
7. Display the element to be deleted.
8. Move head to the next node.
9. Free the memory of the deleted node.
10. Stop.
    
# Program
```
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *head = NULL;

void pop()
{
    struct Node *temp;

    if(head == NULL)
    {
        printf("Stack is empty");
    }
    else
    {
        temp = head;

        printf("Popped element = %d", head->data);

        head = head->next;

        free(temp);
    }
}

int main()
{
    struct Node *p;

    p = malloc(sizeof(struct Node));
    p->data = 10;
    p->next = NULL;
    head = p;

    p = malloc(sizeof(struct Node));
    p->data = 20;
    p->next = head;
    head = p;

    p = malloc(sizeof(struct Node));
    p->data = 30;
    p->next = head;
    head = p;

    pop();

    return 0;
}
```
# Output
Popped element = 30

# Result
Thus, the program to pop an element from the given stack using linked list is verified successfully.

# EXP NO: 28 – C Program to Display Queue Elements Using Linked List
# Aim
To write a C program to display queue elements using linked list.

# Algorithm
1. Start.
2. Define a structure Node containing data and next pointer.
3. Declare front and rear pointers.
4. Initialize both pointers to NULL.
5. Define a function display() to display queue elements.
6. Check whether the queue is empty.
7. If the queue is empty, print "Queue is empty".
8. Otherwise, traverse the linked list from front to NULL.
9. Print the data of each node.
10. Stop.

# Program:
```
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *front = NULL;
struct Node *rear = NULL;

void display()
{
    struct Node *p = front;

    if(front == NULL)
    {
        printf("Queue is empty");
        return;
    }

    while(p != NULL)
    {
        printf("%d ", p->data);
        p = p->next;
    }
}

int main()
{
    struct Node *p;

    p = malloc(sizeof(struct Node));
    p->data = 10;
    p->next = NULL;
    front = rear = p;

    p = malloc(sizeof(struct Node));
    p->data = 20;
    p->next = NULL;
    rear->next = p;
    rear = p;

    p = malloc(sizeof(struct Node));
    p->data = 30;
    p->next = NULL;
    rear->next = p;
    rear = p;

    display();

    return 0;
}
```
# Output
10 20 30

# Result
Thus, the program to display queue elements using linked list is verified successfully.

# EXP NO: 29 – C Program to Insert Elements in Queue Using Linked List
# Aim
To write a C program to insert elements in a queue using linked list.

# Algorithm
1. Start.
2. Define a structure Node containing data and next pointer.
3. Define front and rear pointers and initialize them to NULL.
4. Allocate memory for a new node.
5. Store the given element in the new node.
6. Set the next pointer of the new node to NULL.
7. Check whether the queue is empty.
8. If empty, set both front and rear to the new node.
9. Otherwise, connect the current rear to the new node and update rear.
10. Display the queue elements.
11. Stop.
    
# Program
```
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *front = NULL;
struct Node *rear = NULL;

void enqueue(int value)
{
    struct Node *p;

    p = malloc(sizeof(struct Node));

    p->data = value;
    p->next = NULL;

    if(front == NULL)
    {
        front = rear = p;
    }
    else
    {
        rear->next = p;
        rear = p;
    }
}

void display()
{
    struct Node *p = front;

    while(p != NULL)
    {
        printf("%d ", p->data);
        p = p->next;
    }
}

int main()
{
    enqueue(10);
    enqueue(20);
    enqueue(30);

    display();

    return 0;
}
```
# Output
10 20 30

# Result
Thus, the program to insert elements in queue using linked list is verified successfully.

# EXP NO: 30 – C Function to Find the Peek of Queue Using Linked List
# Aim
To write a C function to retrieve the peek (front element) of a queue implemented using a linked list.

# Algorithm
1. Start.
2. Define a structure Node containing data and next pointer.
3. Declare front and rear pointers.
4. Define a function peek() to retrieve the front element.
5. Check whether the queue is empty.
6. If front is NULL, print "Queue is empty".
7. Otherwise, return the data stored in the front node.
8. Display the peek element.
9. Stop.
    
# Program
```
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *front = NULL;
struct Node *rear = NULL;

int peek()
{
    if(front == NULL)
    {
        printf("Queue is empty");
        return -1;
    }

    return front->data;
}

int main()
{
    struct Node *p;
    int result;

    p = malloc(sizeof(struct Node));
    p->data = 10;
    p->next = NULL;
    front = rear = p;

    p = malloc(sizeof(struct Node));
    p->data = 20;
    p->next = NULL;
    rear->next = p;
    rear = p;

    p = malloc(sizeof(struct Node));
    p->data = 30;
    p->next = NULL;
    rear->next = p;
    rear = p;

    result = peek();

    if(front != NULL)
        printf("Peek element = %d", result);

    return 0;
}
```
# Output
Peek element = 10

# Result
Thus, the program to retrieve the peek (front element) of a queue implemented using linked list is verified successfully.
