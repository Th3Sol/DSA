# Data Structures Practical Programs

## Quick Navigation

1. [Stack Using Array](#1-stack-using-array)
2. [Queue Using Array](#2-queue-using-array)
3. [Linear Search](#3a-linear-search)
4. [Binary Search](#3b-binary-search)
5. [Singly Linked List](#4-singly-linked-list)
6. [Queue Using Singly Linked List](#5-queue-using-singly-linked-list)
7. [Quick Sort](#6a-quick-sort)
8. [Merge Sort](#6b-merge-sort)
9. [Selection Sort](#6c-selection-sort)
10. [Tree Traversal](#9a-tree-traversal)
11. [Graph Traversal (BFS and DFS)](#9b-graph-traversal-bfs-and-dfs)

---

**Note:** Each C++ program is standalone. Practical numbering follows the supplied PDF (1–6 and 9). The missing end of Practical 5 and beginning of Practical 6(c) have been reconstructed. Newline escapes and the Quick Sort partition stopping condition have been normalized.


## 1. Stack Using Array

<a id="1-stack-using-array"></a>

**Note:** Supports push, pop and display. Maximum capacity: 5.

### Algorithm (Pseudocode)

```text
Algorithm STACK
1. START
2. Initialize TOP = -1
3. Repeat the following operations:
   a. If PUSH is selected:
      i. If TOP = MAX - 1
         Print "Stack Overflow"
      ii. Else
         Read ITEM
         TOP = TOP + 1
         STACK[TOP] = ITEM
   b. If POP is selected:
      i. If TOP = -1
         Print "Stack Underflow"
      ii. Else
         Print STACK[TOP]
         TOP = TOP - 1
   c. If DISPLAY is selected:
      i. If TOP = -1
         Print "Stack is Empty"
      ii. Else
         Display elements from TOP to 0
4. STOP
```

### C++ Program

```cpp
#include <iostream>
using namespace std;

#define MAX 5

int stackArr[MAX];
int top = -1;

// Function to insert an element
void push(int value)
{
    if (top == MAX - 1)
        cout << "Stack Overflow\n";
    else
    {
        top++;
        stackArr[top] = value;
        cout << "Element inserted\n";
    }
}

// Function to delete an element
void pop()
{
    if (top == -1)
        cout << "Stack Underflow\n";
    else
    {
        cout << "Deleted element: " << stackArr[top] << endl;
        top--;
    }
}

// Function to display stack
void display()
{
    if (top == -1)
        cout << "Stack is Empty\n";
    else
    {
        for (int i = top; i >= 0; i--)
            cout << stackArr[i] << " ";
        cout << endl;
    }
}

int main()
{
    int choice, value;

    do
    {
        cout << "\n1.Push 2.Pop 3.Display   4.Exit";
        cout << "\nEnter choice: ";
        cin >> choice;

        switch (choice)
        {
            case 1:
            cout << "Enter value: ";
            cin >> value;
            push(value);
            break;
            case 2:
            pop();
            break;
            case 3:
            display();
            break;
        }
    } while (choice != 4);

    return 0;
}
```

## 2. Queue Using Array

<a id="2-queue-using-array"></a>

**Note:** Linear queue with capacity 5. Deleted positions are not reused.

### Algorithm (Pseudocode)

```text
Algorithm QUEUE
1. START
2. Initialize FRONT = -1 and REAR = -1
3. Repeat the following operations:
   a. If ENQUEUE is selected:
      i. If REAR = MAX - 1
         Print "Queue Overflow"
      ii. Else
         Read ITEM
         If FRONT = -1
            FRONT = 0
         REAR = REAR + 1
         QUEUE[REAR] = ITEM
   b. If DEQUEUE is selected:
      i. If FRONT = -1 OR FRONT > REAR
         Print "Queue Underflow"
      ii. Else
         Print QUEUE[FRONT]
         FRONT = FRONT + 1
   c. If DISPLAY is selected:
      i. If FRONT = -1 OR FRONT > REAR
         Print "Queue is Empty"
      ii. Else
         Display elements from FRONT to REAR
4. STOP
```

### C++ Program

```cpp
#include <iostream>
using namespace std;

#define MAX 5

int queueArr[MAX];
int front = -1, rear = -1;

void enqueue(int value)
{
    if (rear == MAX - 1)
        cout << "Queue Overflow\n";
    else
    {
        if (front == -1)
            front = 0;
        rear++;
        queueArr[rear] = value;
        cout << "Element inserted\n";
    }
}

void dequeue()
{
    if (front == -1 || front > rear)
        cout << "Queue Underflow\n";
    else
    {
        cout << "Deleted element: " << queueArr[front] << endl;
        front++;
    }
}

void display()
{
    if (front == -1 || front > rear)
        cout << "Queue is Empty\n";
    else
    {
        for (int i = front; i <= rear; i++)
            cout << queueArr[i] << " ";
        cout << endl;
    }
}

int main()
{
    int choice, value;
    do
    {
        cout << "\n1.Enqueue 2.Dequeue     3.Display   4.Exit";
        cout << "\nEnter choice: ";
        cin >> choice;

        switch (choice)
        {
            case 1:
            cout << "Enter value: ";
            cin >> value;
            enqueue(value);
            break;
            case 2:
            dequeue();
            break;
            case 3:
            display();
            break;
        }
    } while (choice != 4);
    return 0;
}
```

## 3(a). Linear Search

<a id="3a-linear-search"></a>

**Note:** Works on sorted or unsorted arrays (up to 100 elements).

### Algorithm (Pseudocode)

```text
Algorithm LINEAR_SEARCH
1. START
2. Read N
3. Read array A of N elements
4. Read KEY
5. Set FLAG = 0
6. FOR I = 0 to N-1
      If A[I] = KEY
          Print "Element Found"
          Print position I+1
          FLAG = 1
          BREAK
7. If FLAG = 0
      Print "Element Not Found"
8. STOP
```

### C++ Program

```cpp
#include <iostream>
using namespace std;

int main()

{
    int a[100], n, key, flag = 0;

    cout << "Enter number of elements: ";
    cin >> n;

    cout << "Enter array elements: ";
    for (int i = 0; i < n; i++)
        cin >> a[i];

    cout << "Enter element to search: ";
    cin >> key;

    // Linear search
    for (int i = 0; i < n; i++)
    {
        if (a[i] == key)
        {
            cout << "Element found at position " << i + 1;
            flag = 1;
            break;
        }
    }

    if (flag == 0)
        cout << "Element not found";

    return 0;
}
```

## 3(b). Binary Search

<a id="3b-binary-search"></a>

**Note:** Enter elements in ascending order (up to 100 elements).

### Algorithm (Pseudocode)

```text
Algorithm BINARY_SEARCH
1. START
2. Read N
3. Read sorted array A
4. Read KEY
5. Set LOW = 0
6. Set HIGH = N - 1
7. Set FLAG = 0
8. WHILE LOW <= HIGH
      MID = (LOW + HIGH) / 2
      If A[MID] = KEY
          Print "Element Found"
          Print position MID+1
          FLAG = 1
          BREAK
      Else If KEY < A[MID]
          HIGH = MID - 1
      Else
          LOW = MID + 1
9. If FLAG = 0
      Print "Element Not Found"
10. STOP
```

### C++ Program

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a[100], n, key;
    int low, high, mid, flag = 0;

    cout << "Enter number of elements: ";
    cin >> n;

    cout << "Enter sorted array elements: ";
    for (int i = 0; i < n; i++)
        cin >> a[i];

    cout << "Enter element to search: ";
    cin >> key;

    low = 0;
    high = n - 1;

    // Binary search
    while (low <= high)

    {
        mid = (low + high) / 2;

        if (a[mid] == key)
        {
            cout << "Element found at position " << mid + 1;
            flag = 1;
            break;
        }
        else if (key < a[mid])
            high = mid - 1;
        else
            low = mid + 1;
    }

    if (flag == 0)
        cout << "Element not found";

    return 0;
}
```

## 4. Singly Linked List

<a id="4-singly-linked-list"></a>

**Note:** Inserts at the end and deletes the first node.

### Algorithm (Pseudocode)

```text
Algorithm SINGLY_LINKED_LIST
1. START
2. Initialize HEAD = NULL
3. Repeat the following operations:
   a. If INSERT is selected:
      i. Create a new node
      ii. Read DATA
      iii. Set NEW->DATA = DATA
      iv. Set NEW->NEXT = NULL
      v. If HEAD = NULL
            HEAD = NEW
         Else
            Set TEMP = HEAD
            WHILE TEMP->NEXT != NULL
                TEMP = TEMP->NEXT
            Set TEMP->NEXT = NEW
   b. If DELETE is selected:
      i. If HEAD = NULL
            Print "List is Empty"
      ii. Else
            TEMP = HEAD
            HEAD = HEAD->NEXT
            Delete TEMP
   c. If DISPLAY is selected:
      i. Set TEMP = HEAD
      ii. WHILE TEMP != NULL
            Print TEMP->DATA
            TEMP = TEMP->NEXT
4. STOP
```

### C++ Program

```cpp
#include <iostream>
using namespace std;

struct Node
{
    int data;
    Node* next;
};

Node* head = NULL;

// Function to insert node at the end
void insert()
{
    Node* newNode = new Node;

    cout << "Enter data: ";
    cin >> newNode->data;
    newNode->next = NULL;

    if (head == NULL)
        head = newNode;
    else
    {
        Node* temp = head;
        while (temp->next != NULL)
            temp = temp->next;
        temp->next = newNode;
    }

    cout << "Node inserted\n";
}

// Function to delete the first node
void deleteNode()
{
    if (head == NULL)
    {
        cout << "List is Empty\n";
        return;
    }

    Node* temp = head;
    head = head->next;
    delete temp;

    cout << "Node deleted\n";
}

// Function to display list
void display()
{
    Node* temp = head;

    if (head == NULL)
    {
        cout << "List is Empty\n";
        return;
    }

    while (temp != NULL)
    {
        cout << temp->data << " -> ";
        temp = temp->next;
    }
    cout << "NULL\n";
}

int main()
{
    int choice;
    do
    {
        cout << "\n1.Insert 2.Delete    3.Display   4.Exit";
        cout << "\nEnter choice: ";
        cin >> choice;

        switch (choice)
        {
            case 1: insert(); break;
            case 2: deleteNode(); break;
            case 3: display(); break;
        }
    } while (choice != 4);

    return 0;
}
```

## 5. Queue Using Singly Linked List

<a id="5-queue-using-singly-linked-list"></a>

**Note:** Enqueue at the rear and dequeue from the front.

### Algorithm (Pseudocode)

```text
Algorithm QUEUE_USING_LINKED_LIST
1. START
2. Initialize FRONT = NULL and REAR = NULL
3. Repeat the following operations:
   a. If ENQUEUE is selected:

      i. Create a new node
      ii. Read DATA
      iii. Set NEW->NEXT = NULL
      iv. If FRONT = NULL
            FRONT = REAR = NEW
         Else
            REAR->NEXT = NEW
            REAR = NEW
   b. If DEQUEUE is selected:
      i. If FRONT = NULL
            Print "Queue Underflow"
      ii. Else
            TEMP = FRONT
            FRONT = FRONT->NEXT
            If FRONT = NULL
               REAR = NULL
            Delete TEMP
   c. If DISPLAY is selected:
      i. Set TEMP = FRONT
      ii. WHILE TEMP != NULL
            Print TEMP->DATA
            TEMP = TEMP->NEXT
4. STOP
```

### C++ Program

```cpp
#include <iostream>
using namespace std;

struct Node
{
    int data;
    Node* next;
};

Node* front = NULL;
Node* rear = NULL;

// Function to insert element
void enqueue()
{
    Node* newNode = new Node;

    cout << "Enter data: ";
    cin >> newNode->data;
    newNode->next = NULL;

    if (front == NULL)
        front = rear = newNode;
    else
    {
        rear->next = newNode;
        rear = newNode;
    }

    cout << "Element inserted\n";
}

// Function to delete element
void dequeue()
{
    if (front == NULL)
    {
        cout << "Queue Underflow\n";
        return;
    }

    Node* temp = front;
    cout << "Deleted element: " << temp->data << endl;

    front = front->next;

    if (front == NULL)
        rear = NULL;

    delete temp;
}

// Function to display queue
void display()
{
    Node* temp = front;
    if (front == NULL)
    {
        cout << "Queue is Empty\n";
        return;
    }
    while (temp != NULL)
    {
        cout << temp->data << " ";
        temp = temp->next;
    }
    cout << endl;
}

int main()
{
    int choice;
    do
    {
        cout << "\n1.Enqueue 2.Dequeue 3.Display 4.Exit";
        cout << "\nEnter choice: ";
        cin >> choice;
        switch (choice)
        {
            case 1: enqueue(); break;
            case 2: dequeue(); break;
            case 3: display(); break;
        }
    } while (choice != 4);
    return 0;
}
```

## 6(a). Quick Sort

<a id="6a-quick-sort"></a>

**Note:** Uses the first element as pivot. Maximum 100 elements.

### Algorithm (Pseudocode)

**Note:** Pseudocode adjusted to match the existing C++ implementation.

```text
Algorithm QUICK SORT (P, Q)
  QUICKSORT(P, Q)
  {
      if (P < Q) then
      {
          J := PARTITION(A, P, Q+1);
          QUICKSORT(P, J-1);
          QUICKSORT(J+1, Q);
      }
  }

  PARTITION(A, M, P)
  {
      V := A[M]; I := M; J := P;

       repeat
       {
           repeat
               I := I+1;
           until (I >= P or A[I] > V);

            repeat
                J := J-1;
            until (A[J] <= V);

            if (I < J) then
                INTERCHANGE(A, I, J);

       } until (I >= J);

       A[M] := A[J];
       A[J] := V;
       return J;
  }

  INTERCHANGE(A, I, J)
  {
      P := A[I];
      A[I] := A[J];
      A[J] := P;
  }
```

### C++ Program

```cpp
#include <iostream>
using namespace std;

void interchange(int a[], int i, int j)
{
    int p = a[i];
    a[i] = a[j];
    a[j] = p;
}

int partition(int a[], int m, int p)
{
    int v = a[m];
    int i = m;
    int j = p;

    do
    {
        do
        {
            i++;
        } while (i < p && a[i] <= v);

        do
        {
            j--;
        } while (a[j] > v);

        if (i < j)

            interchange(a, i, j);

    } while (i < j);

    a[m] = a[j];
    a[j] = v;
    return j;
}

void quickSort(int a[], int p, int q)
{
    if (p < q)
    {
        int j = partition(a, p, q + 1);
        quickSort(a, p, j - 1);
        quickSort(a, j + 1, q);
    }
}

int main()
{
    int a[100], n;

    cout << "Enter number of elements: ";
    cin >> n;

    cout << "Enter elements: ";
    for (int i = 0; i < n; i++)
        cin >> a[i];

    quickSort(a, 0, n - 1);

    cout << "Sorted array: ";
    for (int i = 0; i < n; i++)
        cout << a[i] << " ";

    return 0;
}
```

## 6(b). Merge Sort

<a id="6b-merge-sort"></a>

**Note:** Maximum 100 elements.

### Algorithm (Pseudocode)

**Note:** Pseudocode adjusted to match the existing C++ implementation.

```text
Algorithm MERGE SORT (LOW, HIGH)
  MERGESORT(LOW, HIGH)
  {
      if (LOW < HIGH) then
      {
          MID := [(LOW + HIGH) / 2];
          MERGESORT(LOW, MID);
          MERGESORT(MID+1, HIGH);
          MERGE(LOW, MID, HIGH);
      }
  }

  MERGE(LOW, MID, HIGH)
  {
      K := LOW;
      I := LOW;
      J := MID+1;

       while ((I <= MID) and (J <= HIGH)) do
       {
           if (A[I] <= A[J]) then
           {
                B[K] := A[I];
                K := K+1;
                I := I+1;
           }
           else
           {
                B[K] := A[J];
                K := K+1;
                J := J+1;
           }
       }

       if (I > MID) then
            for X := J to HIGH do
            {
                B[K] := A[X];
                K := K+1;
            }
       else
            for X := I to MID do
            {
                B[K] := A[X];
                K := K+1;
            }

       for K := LOW to HIGH do
           A[K] := B[K];
  }
```

### C++ Program

```cpp
#include <iostream>
using namespace std;

int a[100], b[100];

void merge(int low, int mid, int high)
{
    int k = low;
    int i = low;
    int j = mid + 1;

    while (i <= mid && j <= high)
    {
        if (a[i] <= a[j])
            b[k++] = a[i++];
        else
            b[k++] = a[j++];
    }

    if (i > mid)
    {
        for (int x = j; x <= high; x++)
            b[k++] = a[x];

    }
    else
    {
        for (int x = i; x <= mid; x++)
            b[k++] = a[x];
    }

    for (int x = low; x <= high; x++)
        a[x] = b[x];
}

void mergeSort(int low, int high)
{
    if (low < high)
    {
        int mid = (low + high) / 2;
        mergeSort(low, mid);
        mergeSort(mid + 1, high);
        merge(low, mid, high);
    }
}

int main()
{
    int n;

    cout << "Enter number of elements: ";
    cin >> n;

    cout << "Enter elements: ";
    for (int i = 0; i < n; i++)
        cin >> a[i];

    mergeSort(0, n - 1);

    cout << "Sorted array: ";
    for (int i = 0; i < n; i++)
        cout << a[i] << " ";

    return 0;
}
```

## 6(c). Selection Sort

<a id="6c-selection-sort"></a>

**Note:** Maximum 100 elements.

### Algorithm (Pseudocode)

**Note:** Algorithm reconstructed from the existing C++ program because the PDF omits this portion.

```text
Algorithm SELECTION_SORT
1. START
2. Read N and array A of N elements
3. FOR I = 0 to N-2
      MIN = I
      FOR J = I+1 to N-1
          If A[J] < A[MIN]
              MIN = J
      Swap A[I] and A[MIN]
4. Display sorted array A
5. STOP
```

### C++ Program

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

int main()
{
    int a[100], n, minIndex;

    cout << "Enter number of elements: ";
    cin >> n;

    cout << "Enter elements: ";
    for (int i = 0; i < n; i++)
        cin >> a[i];

    for (int i = 0; i < n - 1; i++)
    {
        minIndex = i;
        for (int j = i + 1; j < n; j++)
            if (a[j] < a[minIndex])
                minIndex = j;
        swap(a[i], a[minIndex]);
    }

    cout << "Sorted array: ";
    for (int i = 0; i < n; i++)
        cout << a[i] << " ";

    return 0;
}
```

## 9(a). Tree Traversal

<a id="9a-tree-traversal"></a>

**Note:** Inorder, preorder and postorder traversal of a fixed binary tree.

### Algorithm (Pseudocode)

```text
1. Inorder Traversal
  Algorithm INORDER(ROOT)
  1. If ROOT != NULL
        INORDER(ROOT->LEFT)
        Print ROOT->DATA
        INORDER(ROOT->RIGHT)
  2. STOP

2. Preorder Traversal
  Algorithm PREORDER(ROOT)
  1. If ROOT != NULL
        Print ROOT->DATA
        PREORDER(ROOT->LEFT)
        PREORDER(ROOT->RIGHT)
  2. STOP

3. Postorder Traversal
  Algorithm POSTORDER(ROOT)
  1. If ROOT != NULL
        POSTORDER(ROOT->LEFT)
        POSTORDER(ROOT->RIGHT)
        Print ROOT->DATA
  2. STOP
```

### C++ Program

```cpp
#include <iostream>
using namespace std;

struct Node
{
    int data;
    Node* left;
    Node* right;
};

Node* createNode(int value)
{
    Node* newNode = new Node;
    newNode->data = value;
    newNode->left = NULL;
    newNode->right = NULL;
    return newNode;
}

void inorder(Node* root)

{
    if (root != NULL)
    {
        inorder(root->left);
        cout << root->data << " ";
        inorder(root->right);
    }
}

void preorder(Node* root)
{
    if (root != NULL)
    {
        cout << root->data << " ";
        preorder(root->left);
        preorder(root->right);
    }
}

void postorder(Node* root)
{
    if (root != NULL)
    {
        postorder(root->left);
        postorder(root->right);
        cout << root->data << " ";
    }
}

int main()
{
    // Creating a binary tree
    Node* root = createNode(1);
    root->left = createNode(2);
    root->right = createNode(3);
    root->left->left = createNode(4);
    root->left->right = createNode(5);

    cout << "Inorder: ";
    inorder(root);

    cout << "\nPreorder: ";
    preorder(root);

    cout << "\nPostorder: ";
    postorder(root);

    return 0;
}
```

**Output:**

```text
Inorder: 4 2 5 1 3
Preorder: 1 2 4 5 3
Postorder: 4 5 2 1 3
```

## 9(b). Graph Traversal (BFS and DFS)

<a id="9b-graph-traversal-bfs-and-dfs"></a>

**Note:** Enter a 0/1 adjacency matrix for up to 10 vertices. Vertices are numbered from 0.

### Algorithm (Pseudocode)

```text
1. Breadth First Search (BFS) – Algorithm
  Algorithm BFS(G, START)
  1. START
  2. Initialize all vertices as unvisited.
  3. Create an empty QUEUE.
  4. Mark START as visited.
  5. Insert START into QUEUE.
  6. WHILE QUEUE is not empty:
        V = Delete from QUEUE
        Print V
        FOR each adjacent vertex U of V:
           If U is not visited:
              Mark U as visited
              Insert U into QUEUE
  7. STOP

2. Depth First Search (DFS) – Algorithm
  Algorithm DFS(G, V)
  1. START

  2. Mark V as visited.
  3. Print V.
  4. FOR each adjacent vertex U of V:
        If U is not visited:
           DFS(G, U)
  5. STOP
```

### C++ Program

```cpp
#include <iostream>
#include <queue>
using namespace std;

int graph[10][10];
int visited[10];
int n;

// Function for BFS
void BFS(int start)
{
    queue<int> q;

    for (int i = 0; i < n; i++)
        visited[i] = 0;

    visited[start] = 1;
    q.push(start);

    cout << "BFS Traversal: ";

    while (!q.empty())
    {
        int v = q.front();
        q.pop();

        cout << v << " ";

        for (int i = 0; i < n; i++)
        {
            if (graph[v][i] == 1 && visited[i] == 0)
            {
                visited[i] = 1;
                q.push(i);
            }
        }
    }
}

// Function for DFS
void DFS(int v)
{
    visited[v] = 1;
    cout << v << " ";

    for (int i = 0; i < n; i++)
    {
        if (graph[v][i] == 1 && visited[i] == 0)
            DFS(i);
    }
}

int main()
{
    int start;

    cout << "Enter number of vertices: ";
    cin >> n;

    cout << "Enter adjacency matrix:\n";
    for (int i = 0; i < n; i++)
    {
        for (int j = 0; j < n; j++)
            cin >> graph[i][j];
    }

    cout << "Enter starting vertex (0 to " << n - 1 << "): ";
    cin >> start;

    BFS(start);

    for (int i = 0; i < n; i++)
        visited[i] = 0;

    cout << "\nDFS Traversal: ";
    DFS(start);

    return 0;
}
```

**Example input:**

```text
4
0 1 1 0
1 0 0 1
1 0 0 1
0 1 1 0
0
```

**Output:**

```text
BFS Traversal: 0 1 2 3
DFS Traversal: 0 1 3 2
```

