week 1 
include <iostream>
using namespace std;

class ArrayList
{
private:
    int arr[#100];
    int size;

public:

    ArrayList()
    {
        size = 0;
    }


    void insertAtEnd(int value)
    {
        arr[size] = value;
        size++;
    }

    void insertAtStart(int value)
    {
        for (int i = size; i > 0; i--)
        {
            arr[i] = arr[i - 1];
        }

        arr[0] = value;
        size++;
    }

  
    void insertAfter(int specificValue, int value)
    {
        for (int i = 0; i < size; i++)
        {
            if (arr[i] == specificValue)
            {
                for (int j = size; j > i + 1; j--)
                {
                    arr[j] = arr[j - 1];
                }

                arr[i + 1] = value;
                size++;
                return;
            }
        }

        cout << "Specific value not found!" << endl;
    }


    void insertBefore(int specificValue, int value)
    {
        for (int i = 0; i < size; i++)
        {
            if (arr[i] == specificValue)
            {
                for (int j = size; j > i; j--)
                {
                    arr[j] = arr[j - 1];
                }

                arr[i] = value;
                size++;
                return;
            }
        }

        cout << "Specific value not found!" << endl;
    }

    void display()
    {
        for (int i = 0; i < size; i++)
        {
            cout << arr[i] << " ";
        }

        cout << endl;
    }

    
    void deleteFromEnd()
    {
        if (size > 0)
        {
            size--;
        }
        else
        {
            cout << "List is empty!" << endl;
        }
    }

    void deleteFromStart()
    {
        if (size > 0)
        {
            for (int i = 0; i < size - 1; i++)
            {
                arr[i] = arr[i + 1];
            }

            size--;
        }
        else
        {
            cout << "List is empty!" << endl;
        }
    }

    void deleteSpecific(int value)
    {
        for (int i = 0; i < size; i++)
        {
            if (arr[i] == value)
            {
                for (int j = i; j < size - 1; j++)
                {
                    arr[j] = arr[j + 1];
                }

                size--;
                return;
            }
        }

        cout << "Value not found!" << endl;
    }
};


int main()
{
    ArrayList list;

    list.insertAtEnd(10);
    list.insertAtEnd(20);
    list.insertAtEnd(30);

    list.insertAtStart(5);

    list.insertAfter(20, 25);

    list.insertBefore(30, 27);

    cout << "Array List: ";
    list.display();

    list.deleteFromEnd();

    cout << "After deleting from end: ";
    list.display();

    list.deleteFromStart();

    cout << "After deleting from start: ";
    list.display();

    list.deleteSpecific(20);

    cout << "After deleting 20: ";
    list.display();

    return 0;
} 
 week 2 
 #include <iostream>
using namespace std;
struct NodeT{
    int data;
    NodeT *next;
};
NodeT *insert(NodeT *last, int x)
{
    NodeT *p = new NodeT;
    p->data = x;
    p->next = NULL;
    if(last != NULL)
        last->next = p;
    return p;
}
void display(NodeT *p)
{
    while(p != NULL)
    {
        cout << p->data << " ";
        p = p->next;
    }
}
int main(){
    NodeT *a = NULL, *b = NULL, *c = NULL;
    NodeT *last = NULL;
    a = insert(NULL, 12);
    last = a;
    last = insert(last, 5);
    last = insert(last, 21);

    b = insert(NULL, 8);
    last = b;
    last = insert(last, 17);
    last = insert(last, 3);
    NodeT *p = a;
    while(p != NULL)
    {
        if(c == NULL)
        {
            c = insert(NULL, p->data);
            last = c;
        }
        else
            last = insert(last, p->data);
        p = p->next;
    }
    p = b;
    while(p != NULL)
    {
        last = insert(last, p->data);
        p = p->next;
    }
    cout << "First list: ";
    display(a);
    cout << "\nSecond list: ";
    display(b);
    cout << "\nMerged list: ";
    display(c);
    return 0;}
    week 3 
    #include <iostream>
using namespace std;

// Node structure for doubly linked list
struct Node {
    int data;       // Data stored in the node
    Node *prev;     // Pointer to the previous node
    Node *next;     // Pointer to the next node
};
 
// Global pointers to keep track of the list
Node *head = NULL;  // Points to the first node
Node *tail = NULL;  // Points to the last node

// Insert a new node at the end of the list
void insert(int val) {
    Node *newNode = new Node;   // Create a new node
    newNode->data = val;        // Assign the value
    newNode->prev = NULL;       // Initially no previous node
    newNode->next = NULL;       // Initially no next node

    if (head == NULL) {
        // List is empty → new node becomes both head and tail
        head = newNode;
        tail = newNode;
    }
    else {
        // Link the new node after the current tail
        tail->next = newNode;
        newNode->prev = tail;
        tail = newNode;         // Update tail to the new node
    }
}

// Display the list from head to tail
void display() {
    Node *temp = head;          // Start from the head

    while (temp != NULL) {
        cout << temp->data;

        // Print the link only if there is a next node
        if (temp->next != NULL)
            cout << " <-> ";

        temp = temp->next;      // Move to the next node
    }
    cout << endl;
}

// Reverse the doubly linked list
void reverse() {
    // Nothing to reverse if list is empty or has only one node
    if (head == NULL || head->next == NULL)
        return;

    Node *current = head;
    Node *temp = NULL;

    // Traverse the list and swap prev and next pointers of each node
    while (current != NULL) {
        // Swap the prev and next pointers
        temp = current->prev;
        current->prev = current->next;
        current->next = temp;

        // Move to the next node (which is now stored in prev after swapping)
        current = current->prev;
    }

    // After reversing, swap head and tail
    temp = head;
    head = tail;
    tail = temp;
}

int main() {
    // Insert some values into the list
    insert(10);
    insert(20);
    insert(30);
    insert(40);
    insert(50);

    cout << "Original List: ";
    display();

    // Reverse the list
    reverse();

    cout << "After Reverse: ";
    display();

    return 0;
}
week 4 
#include <iostream>
using namespace std;

struct Node
{
    int data;
    Node* next;
};

void insert(Node*& head, int value)
{
    Node* newNode = new Node;
    newNode->data = value;
    newNode->next = NULL;

    if (head == NULL)
    {
        head = newNode;
        newNode->next = head;
        return;
    }

    Node* temp = head;
    while (temp->next != head)
        temp = temp->next;

    temp->next = newNode;
    newNode->next = head;
}

void deleteEven(Node*& head)
{
    if (head == NULL)
        return;

    Node* current = head;
    Node* previous = NULL;

    do
    {
        Node* nextNode = current->next;

        if (current->data % 2 == 0)
        {
            if (current == head)
            {
                Node* last = head;
                while (last->next != head)
                    last = last->next;

                if (head->next == head)
                {
                    delete head;
                    head = NULL;
                    return;
                }

                head = head->next;
                last->next = head;
                delete current;
                current = head;
                continue;
            }
            else
            {
                previous->next = nextNode;
                delete current;
            }
        }
        else
        {
            previous = current;
        }

        current = nextNode;

    } while (current != head);
}

void display(Node* head)
{
    if (head == NULL)
        return;

    Node* temp = head;

    do
    {
        cout << temp->data << " ";
        temp = temp->next;
    } while (temp != head);
}

int main()
{
    Node* head = NULL;

    insert(head, 10);
    insert(head, 15);
    insert(head, 20);
    insert(head, 25);
    insert(head, 30);

    cout << "Before deletion: ";
    display(head);

    deleteEven(head);

    cout << "\nAfter deleting even values: ";
    display(head);

    return 0;
}
week 5 
#include <iostream>
#include <stack>
using namespace std;

bool isBalanced(string str)
{
    stack<char> s;

    for(int i = 0; i < str.length(); i++)
    {
        if(str[i] == '(' || str[i] == '[' || str[i] == '{')
        {
            s.push(str[i]);
        }
        else if(str[i] == ')' || str[i] == ']' || str[i] == '}')
        {
            if(s.empty())
                return false;

            char top = s.top();
            s.pop();

            if(str[i] == ')' && top != '(')
                return false;

            if(str[i] == ']' && top != '[')
                return false;

            if(str[i] == '}' && top != '{')
                return false;
        }
    }

    return s.empty();
}

int main()
{
    string str;

    cout << "Enter brackets: ";
    cin >> str;

    if(isBalanced(str))
        cout << "Balanced";
    else
        cout << "Not Balanced";

    return 0;
}
week 6 
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

class Queue {
    Node* front;
    Node* rear;

public:
    Queue() {
        front = rear = NULL;
    }

    bool isEmpty() {
        return front == NULL;
    }

    void enqueue(int value) {
        Node* newNode = new Node;
        newNode->data = value;
        newNode->next = NULL;

        if (rear == NULL) {
            front = rear = newNode;
            return;
        }
        rear->next = newNode;
        rear = newNode;
    }

    void dequeue() {
        if (isEmpty()) {
            cout << "Queue is empty" << endl;
            return;
        }
        Node* temp = front;
        front = front->next;
        if (front == NULL)
            rear = NULL;
        cout << temp->data << " removed" << endl;
        delete temp;
    }

    void peek() {
        if (isEmpty()) {
            cout << "Queue is empty" << endl;
            return;
        }
        cout << "Front element: " << front->data << endl;
    }

    void display() {
        if (isEmpty()) {
            cout << "Queue is empty" << endl;
            return;
        }
        Node* temp = front;
        while (temp != NULL) {
            cout << temp->data << " ";
            temp = temp->next;
        }
        cout << endl;
    }
};

int main() {
    Queue q;
    int choice, value;

    do {
        cout << "\n1. Enqueue\n2. Dequeue\n3. Front element\n4. Display\n0. Exit\n";
        cout << "Enter choice: ";
        cin >> choice;

        switch (choice) {
        case 1:
            cout << "Enter value: ";
            cin >> value;
            q.enqueue(value);
            break;
        case 2:
            q.dequeue();
            break;
        case 3:
            q.peek();
            break;
        case 4:
            q.display();
            break;
        case 0:
            cout << "Exiting..." << endl;
            break;
        default:
            cout << "Invalid choice" << endl;
        }
    } while (choice != 0);

    return 0;
}

