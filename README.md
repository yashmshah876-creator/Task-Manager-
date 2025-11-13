#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX 50

// Structure for a Task
typedef struct Task {
    int id;
    char name[MAX];
    struct Task *next;
} Task;

// Stack Node
typedef struct StackNode {
    Task *task;
    struct StackNode *next;
} StackNode;

// Queue Node
typedef struct QueueNode {
    Task *task;
    struct QueueNode *next;
} QueueNode;

// Function Prototypes
void addTask(Task **head, StackNode **undoStack, QueueNode **queue, int id, char *name);
void displayTasks(Task *head);
void undoLastTask(Task **head, StackNode **undoStack);
void processTask(Task **head, QueueNode **queue);
void push(StackNode **top, Task *task);
Task *pop(StackNode **top);
void enqueue(QueueNode **front, QueueNode **rear, Task *task);
Task *dequeue(QueueNode **front, QueueNode **rear);

// --- Main Function ---
int main() {
    Task *taskList = NULL;
    StackNode *undoStack = NULL;
    QueueNode *front = NULL, *rear = NULL;
    int choice, id = 1;
    char name[MAX];

    while (1) {
        printf("\n==== TASK MANAGER ====\n");
        printf("1. Add Task\n");
        printf("2. View Tasks\n");
        printf("3. Undo Last Added Task\n");
        printf("4. Process Task (Complete)\n");
        printf("5. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);
        getchar(); // clear newline

        switch (choice) {
            case 1:
                printf("Enter task name: ");
                fgets(name, MAX, stdin);
                name[strcspn(name, "\n")] = 0; // remove newline
                addTask(&taskList, &undoStack, &front, id++, name);
                break;
            case 2:
                displayTasks(taskList);
                break;
            case 3:
                undoLastTask(&taskList, &undoStack);
                break;
            case 4:
                processTask(&taskList, &front);
                break;
            case 5:
                printf("Exiting...\n");
                return 0;
            default:
                printf("Invalid choice! Try again.\n");
        }
    }
}

// --- Function Definitions ---

void addTask(Task **head, StackNode **undoStack, QueueNode **queue, int id, char *name) {
    Task *newTask = (Task *)malloc(sizeof(Task));
    newTask->id = id;
    strcpy(newTask->name, name);
    newTask->next = *head;
    *head = newTask;

    push(undoStack, newTask);
    enqueue(queue, queue, newTask);
    printf("Task added successfully.\n");
}

void displayTasks(Task *head) {
    if (!head) {
        printf("No tasks available.\n");
        return;
    }
    printf("\nCurrent Tasks:\n");
    while (head) {
        printf("ID: %d, Name: %s\n", head->id, head->name);
        head = head->next;
    }
}

void undoLastTask(Task **head, StackNode **undoStack) {
    if (!*undoStack) {
        printf("No task to undo.\n");
        return;
    }
    Task *taskToRemove = pop(undoStack);
    Task *temp = *head, *prev = NULL;
    while (temp && temp != taskToRemove) {
        prev = temp;
        temp = temp->next;
    }
    if (temp) {
        if (prev) prev->next = temp->next;
        else *head = temp->next;
        printf("Undo: Removed task \"%s\".\n", temp->name);
        free(temp);
    }
}

void processTask(Task **head, QueueNode **queue) {
    static QueueNode *rear = NULL;
    Task *taskToProcess = dequeue(queue, &rear);
    if (!taskToProcess) {
        printf("No tasks to process.\n");
        return;
    }
    printf("Processing task \"%s\" (ID %d)... Completed!\n", taskToProcess->name, taskToProcess->id);
}

// Stack Operations
void push(StackNode **top, Task *task) {
    StackNode *newNode = (StackNode *)malloc(sizeof(StackNode));
    newNode->task = task;
    newNode->next = *top;
    *top = newNode;
}

Task *pop(StackNode **top) {
    if (!*top) return NULL;
    StackNode *temp = *top;
    Task *task = temp->task;
    *top = temp->next;
    free(temp);
    return task;
}

// Queue Operations
void enqueue(QueueNode **front, QueueNode **rear, Task *task) {
    QueueNode *newNode = (QueueNode *)malloc(sizeof(QueueNode));
    newNode->task = task;
    newNode->next = NULL;
    if (!*rear) *front = newNode;
    else (*rear)->next = newNode;
    *rear = newNode;
}

Task *dequeue(QueueNode **front, QueueNode **rear) {
    if (!*front) return NULL;
    QueueNode *temp = *front;
    Task *task = temp->task;
    *front = temp->next;
    if (!*front) *rear = NULL;
    free(temp);
    return task;
}
