# Data Structures Lab: Part B Programs

## Contents

1. [Part B - Program 1: Infix to Postfix Expression Conversion using Stack](#part-b---program-1-infix-to-postfix-expression-conversion-using-stack)
2. [Part B - Program 2: Student Records using Singly Linked List](#part-b---program-2-student-records-using-singly-linked-list)
3. [Part B - Program 3: Machine Parts Repository using Binary Search Tree](#part-b---program-3-machine-parts-repository-using-binary-search-tree)
4. [Part B - Program 4: Hierarchical Data using Binary Search Tree](#part-b---program-4-hierarchical-data-using-binary-search-tree)
5. [Part B - Program 5: Employee Records using Hashing with Linear Probing](#part-b---program-5-employee-records-using-hashing-with-linear-probing)
6. [Part B - Program 6: City Connectivity using Graph (Adjacency Matrix and DFS)](#part-b---program-6-city-connectivity-using-graph-adjacency-matrix-and-dfs)

---

## Part B - Program 1: Infix to Postfix Expression Conversion using Stack

```c
#include <stdio.h>
#include <ctype.h>

char stack[20];
int top = -1;

void push(char item) {
    stack[++top] = item;
}

char pop() {
    return stack[top--];
}

int priority(char c) {
    switch (c) {
        case '^':
        case '$': return 3;
        case '*':
        case '/':
        case '%': return 2;
        case '+':
        case '-': return 1;
        default: return 0;
    }
}

void infixtopostfix() {
    char infix[20], postfix[20];
    int i, j = 0;

    printf("Enter infix expression: ");
    fgets(infix, sizeof(infix), stdin);

    for (i = 0; infix[i] != '\0'; i++) {
        if (infix[i] == '\n')
            break;

        if (isalnum((unsigned char)infix[i])) {
            postfix[j++] = infix[i];
        }
        else if (infix[i] == '(' || infix[i] == '{' || infix[i] == '[') {
            push(infix[i]);
        }
        else if (infix[i] == ')' || infix[i] == '}' || infix[i] == ']') {
            while (top != -1 && stack[top] != '(' && stack[top] != '{' && stack[top] != '[') {
                postfix[j++] = pop();
            }
            if (top != -1)
                pop();
        }
        else if (priority(infix[i]) > 0) {
            while (top != -1 && priority(stack[top]) >= priority(infix[i]) &&
                   stack[top] != '(' && stack[top] != '{' && stack[top] != '[') {
                postfix[j++] = pop();
            }
            push(infix[i]);
        }
    }

    while (top != -1)
        postfix[j++] = pop();

    postfix[j] = '\0';

    printf("Postfix: %s\n", postfix);
}

int main() {
    infixtopostfix();
    return 0;
}
```

## Part B - Program 2: Student Records using Singly Linked List

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Node {
    char usn[20];
    char name[30];
    int sem;
    char dept[20];
    struct Node *next;
};

struct Node *first = NULL;

// Create a new student node
struct Node* create() {
    struct Node *p;

    p = (struct Node*)malloc(sizeof(struct Node));

    printf("Enter USN: ");
    scanf("%s", p->usn);

    printf("Enter Name: ");
    scanf("%s", p->name);

    printf("Enter Semester: ");
    scanf("%d", &p->sem);

    printf("Enter Department: ");
    scanf("%s", p->dept);

    p->next = NULL;

    return p;
}

// Insert student at end
void insertEnd() {
    struct Node *p, *q;

    p = create();

    if (first == NULL)
        first = p;
    else {
        q = first;

        while (q->next != NULL)
            q = q->next;

        q->next = p;
    }
}

// Display all students
void display() {
    struct Node *q = first;

    if (first == NULL) {
        printf("List is empty\n");
        return;
    }

    printf("\nUSN\tName\tSem\tDepartment\n");

    while (q != NULL) {
        printf("%s\t%s\t%d\t%s\n", q->usn, q->name, q->sem, q->dept);
        q = q->next;
    }
}

// Display students of a given semester
void displaySemester() {
    struct Node *q = first;
    int sem;

    printf("Enter semester: ");
    scanf("%d", &sem);

    while (q != NULL) {
        if (q->sem == sem)
            printf("%s\t%s\t%d\t%s\n", q->usn, q->name, q->sem, q->dept);

        q = q->next;
    }
}

// Insert a student after a given name
void insertAfter() {
    struct Node *q, *p;
    char name[30];

    printf("Enter name after which to insert: ");
    scanf("%s", name);

    q = first;

    while (q != NULL) {
        if (strcmp(q->name, name) == 0) {
            p = create();
            p->next = q->next;
            q->next = p;
            printf("Student inserted successfully\n");
            return;
        }
        q = q->next;
    }

    printf("Student not found\n");
}

// Delete student using USN
void deleteStudent() {
    struct Node *q, *p;
    char usn[20];

    printf("Enter USN to delete: ");
    scanf("%s", usn);

    q = first;
    p = NULL;

    while (q != NULL) {
        if (strcmp(q->usn, usn) == 0) {
            if (p == NULL)
                first = q->next;
            else
                p->next = q->next;

            free(q);
            printf("Student deleted successfully\n");
            return;
        }
        p = q;
        q = q->next;
    }

    printf("Student not found\n");
}

int main() {
    int choice, n, i;

    while (1) {
        printf("\n--- STUDENT RECORD MENU ---\n");
        printf("1. Create Student List\n");
        printf("2. Display All Students\n");
        printf("3. Display Students by Semester\n");
        printf("4. Insert After Name\n");
        printf("5. Delete Student by USN\n");
        printf("6. Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("Enter number of students: ");
                scanf("%d", &n);
                for (i = 0; i < n; i++)
                    insertEnd();
                printf("List created successfully\n");
                break;
            case 2:
                display();
                break;
            case 3:
                displaySemester();
                break;
            case 4:
                insertAfter();
                break;
            case 5:
                deleteStudent();
                break;
            case 6:
                exit(0);
            default:
                printf("Invalid choice\n");
        }
    }
    return 0;
}
```

## Part B - Program 3: Machine Parts Repository using Binary Search Tree

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Node {
    char partno[20];
    char name[20];
    char model[20];
    char desc[50];
    struct Node *left;
    struct Node *right;
};

struct Node* insertNode(struct Node *root, struct Node *p) {
    if (root == NULL)
        return p;

    if (strcmp(p->partno, root->partno) < 0)
        root->left = insertNode(root->left, p);
    else
        root->right = insertNode(root->right, p);

    return root;
}

struct Node* create() {
    struct Node *p;

    p = (struct Node*)malloc(sizeof(struct Node));

    printf("Enter Part Number: ");
    scanf("%s", p->partno);

    printf("Enter Part Name: ");
    scanf("%s", p->name);

    printf("Enter Model Number: ");
    scanf("%s", p->model);

    printf("Enter Description: ");
    scanf("%s", p->desc);

    p->left = NULL;
    p->right = NULL;

    return p;
}

/* Add a new part */
struct Node* insert(struct Node *root) {
    struct Node *p;

    p = create();

    if (root == NULL)
        return p;

    return insertNode(root, p);
}

/* Search a part */
void search(struct Node *root) {
    char key[20];

    printf("Enter Part Number: ");
    scanf("%s", key);

    while (root != NULL) {
        if (strcmp(key, root->partno) == 0) {
            printf("\nPart Number: %s", root->partno);
            printf("\nPart Name: %s", root->name);
            printf("\nModel Number: %s", root->model);
            printf("\nDescription: %s\n", root->desc);
            return;
        }

        if (strcmp(key, root->partno) < 0)
            root = root->left;
        else
            root = root->right;
    }

    printf("Part not found\n");
}

/* Display all parts */
void display(struct Node *root) {
    if (root != NULL) {
        display(root->left);
        printf("%s\t%s\t%s\t%s\n", root->partno, root->name, root->model, root->desc);
        display(root->right);
    }
}

/* Find smallest node */
struct Node* minNode(struct Node *root) {
    while (root->left != NULL)
        root = root->left;

    return root;
}

/* Delete a part */
struct Node* deletePart(struct Node *root, char key[]) {
    struct Node *temp;

    if (root == NULL) {
        printf("Part not found\n");
        return root;
    }

    if (strcmp(key, root->partno) < 0)
        root->left = deletePart(root->left, key);
    else if (strcmp(key, root->partno) > 0)
        root->right = deletePart(root->right, key);
    else {
        if (root->left == NULL) {
            temp = root->right;
            free(root);
            printf("Part deleted successfully\n");
            return temp;
        }

        if (root->right == NULL) {
            temp = root->left;
            free(root);
            printf("Part deleted successfully\n");
            return temp;
        }

        temp = minNode(root->right);

        strcpy(root->partno, temp->partno);
        strcpy(root->name, temp->name);
        strcpy(root->model, temp->model);
        strcpy(root->desc, temp->desc);

        root->right = deletePart(root->right, temp->partno);
    }

    return root;
}

int main() {
    struct Node *root = NULL;
    char key[20];
    int choice;

    while (1) {
        printf("\n\n--- PART INVENTORY ---");
        printf("\n1. Add Part");
        printf("\n2. Remove Part");
        printf("\n3. Search Part");
        printf("\n4. Display All Parts");
        printf("\n5. Exit");
        printf("\nEnter choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                root = insert(root);
                printf("Part added successfully\n");
                break;
            case 2:
                printf("Enter Part Number to delete: ");
                scanf("%s", key);
                root = deletePart(root, key);
                break;
            case 3:
                search(root);
                break;
            case 4:
                printf("\nPart No\tName\tModel\tDescription\n");
                display(root);
                break;
            case 5:
                exit(0);
            default:
                printf("Invalid choice\n");
        }
    }
    return 0;
}
```

## Part B - Program 4: Hierarchical Data using Binary Search Tree

```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int key;
    struct Node *left;
    struct Node *right;
};

/* Create a new node */
struct Node* create(int key) {
    struct Node *p;

    p = (struct Node*)malloc(sizeof(struct Node));
    p->key = key;
    p->left = NULL;
    p->right = NULL;

    return p;
}

/* Insert a key */
struct Node* insert(struct Node *root, int key) {
    if (root == NULL)
        return create(key);

    if (key < root->key)
        root->left = insert(root->left, key);
    else if (key > root->key)
        root->right = insert(root->right, key);

    return root;
}

/* Inorder traversal */
void inorder(struct Node *root) {
    if (root != NULL) {
        inorder(root->left);
        printf("%d ", root->key);
        inorder(root->right);
    }
}

/* Search a key */
void search(struct Node *root, int key) {
    if (root == NULL) {
        printf("Key not found\n");
        return;
    }

    if (root->key == key) {
        printf("Key found\n");
        return;
    }

    if (key < root->key)
        search(root->left, key);
    else
        search(root->right, key);
}

int main() {
    struct Node *root = NULL;
    int choice, key;

    while (1) {
        printf("\n\n--- BINARY SEARCH TREE ---");
        printf("\n1. Insert");
        printf("\n2. Display");
        printf("\n3. Search");
        printf("\n4. Exit");
        printf("\nEnter choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("Enter key: ");
                scanf("%d", &key);
                root = insert(root, key);
                printf("Key inserted successfully\n");
                break;
            case 2:
                printf("Tree elements: ");
                inorder(root);
                printf("\n");
                break;
            case 3:
                printf("Enter key to search: ");
                scanf("%d", &key);
                search(root, key);
                break;
            case 4:
                exit(0);
            default:
                printf("Invalid choice\n");
        }
    }
    return 0;
}
```

## Part B - Program 5: Employee Records using Hashing with Linear Probing

```c
#include <stdio.h>
#include <string.h>

#define SIZE 10

struct employee {
    int empno;
    char name[20];
    char desig[20];
    char dept[20];
    int used;
};

struct employee ht[SIZE];

/* Hash function */
int hash(int empno) {
    return empno % SIZE;
}

/* Add employee */
void add() {
    struct employee e;
    int i, index;

    printf("Enter Emp No: ");
    scanf("%d", &e.empno);

    printf("Enter Name: ");
    scanf("%s", e.name);

    printf("Enter Designation: ");
    scanf("%s", e.desig);

    printf("Enter Department: ");
    scanf("%s", e.dept);

    index = hash(e.empno);

    /* Linear probing */
    i = index;

    while (ht[i].used == 1) {
        i = (i + 1) % SIZE;

        if (i == index) {
            printf("Hash table is full\n");
            return;
        }
    }

    ht[i] = e;
    ht[i].used = 1;

    printf("Employee added at index %d\n", i);
}

/* Search employee */
void search() {
    int empno, i, index;

    printf("Enter Emp No to search: ");
    scanf("%d", &empno);

    index = hash(empno);
    i = index;

    while (ht[i].used == 1) {
        if (ht[i].empno == empno) {
            printf("\nEmployee Found\n");
            printf("Emp No: %d\n", ht[i].empno);
            printf("Name: %s\n", ht[i].name);
            printf("Designation: %s\n", ht[i].desig);
            printf("Department: %s\n", ht[i].dept);
            return;
        }

        i = (i + 1) % SIZE;

        if (i == index)
            break;
    }

    printf("Employee not found\n");
}

/* Delete employee */
void delete() {
    int empno, i, index;

    printf("Enter Emp No to delete: ");
    scanf("%d", &empno);

    index = hash(empno);
    i = index;

    while (ht[i].used == 1) {
        if (ht[i].empno == empno) {
            ht[i].used = 0;
            printf("Employee deleted\n");
            return;
        }

        i = (i + 1) % SIZE;

        if (i == index)
            break;
    }

    printf("Employee not found\n");
}

/* Display by department */
void display() {
    char dept[20];
    int i, found = 0;

    printf("Enter Department: ");
    scanf("%s", dept);

    printf("\nEmployees in %s department:\n", dept);

    for (i = 0; i < SIZE; i++) {
        if (ht[i].used == 1 && strcmp(ht[i].dept, dept) == 0) {
            printf("%d %s %s %s\n", ht[i].empno, ht[i].name, ht[i].desig, ht[i].dept);
            found = 1;
        }
    }

    if (found == 0)
        printf("No employees found\n");
}

int main() {
    int choice, i;

    /* Initialize hash table */
    for (i = 0; i < SIZE; i++)
        ht[i].used = 0;

    while (1) {
        printf("\n1. Add Employee");
        printf("\n2. Search Employee");
        printf("\n3. Delete Employee");
        printf("\n4. Display by Department");
        printf("\n5. Exit");
        printf("\nEnter choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: add(); break;
            case 2: search(); break;
            case 3: delete(); break;
            case 4: display(); break;
            case 5: return 0;
            default: printf("Invalid choice\n");
        }
    }
}
```

## Part B - Program 6: City Connectivity using Graph (Adjacency Matrix and DFS)

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX_CITIES 20
#define NAME_LEN 50

char cityNames[MAX_CITIES][NAME_LEN];
int adjMatrix[MAX_CITIES][MAX_CITIES];
int numCities = 0;

int getCityIndex(const char *name) {
    for (int i = 0; i < numCities; i++) {
        if (strcmp(cityNames[i], name) == 0) {
            return i;
        }
    }
    return -1;
}

void createGraph() {
    int roads;

    printf("\nEnter number of cities (N, max %d): ", MAX_CITIES);
    if (scanf("%d", &numCities) != 1 || numCities <= 0 || numCities > MAX_CITIES) {
        printf("Invalid number of cities!\n");
        numCities = 0;
        return;
    }

    for (int i = 0; i < numCities; i++) {
        for (int j = 0; j < numCities; j++) {
            adjMatrix[i][j] = 0;
        }
    }

    printf("Enter names of %d cities:\n", numCities);
    for (int i = 0; i < numCities; i++) {
        printf(" City %d: ", i + 1);
        scanf(" %[^\n]", cityNames[i]);
    }

    printf("\nEnter total number of bidirectional roads: ");
    scanf("%d", &roads);

    for (int i = 0; i < roads; i++) {
        char src[NAME_LEN], dest[NAME_LEN];

        printf(" Road %d (format: CityA CityB): ", i + 1);
        scanf(" %s %s", src, dest);

        int u = getCityIndex(src);
        int v = getCityIndex(dest);

        if (u != -1 && v != -1) {
            adjMatrix[u][v] = 1;
            adjMatrix[v][u] = 1;
        } else {
            printf(" Error: City '%s' or '%s' not found. Skipping road.\n", src, dest);
        }
    }

    printf("Graph created successfully.\n");
}

void displayGraph() {
    if (numCities == 0) {
        printf("\nGraph is empty! Create the graph first.\n");
        return;
    }

    printf("\n--- GRAPH (ADJACENCY MATRIX) ---\n");
    printf("%-15s", "");
    for (int i = 0; i < numCities; i++) {
        printf("%-15s", cityNames[i]);
    }
    printf("\n");

    for (int i = 0; i < numCities; i++) {
        printf("%-15s", cityNames[i]);
        for (int j = 0; j < numCities; j++) {
            printf("%-15d", adjMatrix[i][j]);
        }
        printf("\n");
    }
}

void dfs(int current, int visited[]) {
    visited[current] = 1;

    for (int i = 0; i < numCities; i++) {
        if (adjMatrix[current][i] == 1 && !visited[i]) {
            dfs(i, visited);
        }
    }
}

void printReachableCities() {
    if (numCities == 0) {
        printf("\nGraph is empty!\n");
        return;
    }

    char startCity[NAME_LEN];

    printf("\nEnter starting city: ");
    scanf(" %[^\n]", startCity);

    int startIdx = getCityIndex(startCity);
    if (startIdx == -1) {
        printf("City '%s' not found in graph.\n", startCity);
        return;
    }

    int visited[MAX_CITIES] = {0};
    dfs(startIdx, visited);

    printf("\nCities reachable from '%s':\n", startCity);

    int count = 0;
    for (int i = 0; i < numCities; i++) {
        if (i != startIdx && visited[i]) {
            printf(" - %s\n", cityNames[i]);
            count++;
        }
    }

    if (count == 0) {
        printf(" No other cities are reachable from %s.\n", startCity);
    }
}

void checkConnection() {
    if (numCities == 0) {
        printf("\nGraph is empty!\n");
        return;
    }

    char cityA[NAME_LEN], cityB[NAME_LEN];

    printf("\nEnter First City: ");
    scanf(" %[^\n]", cityA);
    printf("Enter Second City: ");
    scanf(" %[^\n]", cityB);

    int u = getCityIndex(cityA);
    int v = getCityIndex(cityB);

    if (u == -1 || v == -1) {
        printf("One or both cities not found in graph.\n");
        return;
    }

    int visited[MAX_CITIES] = {0};
    dfs(u, visited);

    if (visited[v]) {
        printf("\nResult: YES, '%s' and '%s' are connected via road.\n", cityA, cityB);
    } else {
        printf("\nResult: NO, '%s' and '%s' are NOT connected via road.\n", cityA, cityB);
    }
}

int main() {
    int choice;

    while (1) {
        printf("\n========= CITY CONNECTIVITY GRAPH MENU =========\n");
        printf("1. Create City Road Graph\n");
        printf("2. Display Graph (Adjacency Matrix)\n");
        printf("3. Print Reachable Cities from a Given City\n");
        printf("4. Check if Two Cities are Connected\n");
        printf("5. Exit\n");
        printf("Enter your choice (1-5): ");

        if (scanf("%d", &choice) != 1) {
            printf("Invalid input! Exiting.\n");
            break;
        }

        switch (choice) {
            case 1:
                createGraph();
                break;
            case 2:
                displayGraph();
                break;
            case 3:
                printReachableCities();
                break;
            case 4:
                checkConnection();
                break;
            case 5:
                printf("Exiting system. Goodbye!\n");
                return 0;
            default:
                printf("Invalid option! Select between 1 and 5.\n");
        }
    }
    return 0;
}
```
