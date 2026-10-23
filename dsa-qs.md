**1. Write a program that uses functions to perform the following operations on singly linked list.:  i) Creation ii) Insertion iii) Deletion iv) Traversal**

```c
#include <stdio.h>
#include <stdlib.h>

// Structure representation of a Node
struct Node {
    int data;
    struct Node* next;
};

// Function prototypes
struct Node* createNode(int value);
void insertAtBeginning(struct Node** headRef, int value);
void insertAtEnd(struct Node** headRef, int value);
void insertAtPosition(struct Node** headRef, int value, int position);
void deleteFromBeginning(struct Node** headRef);
void deleteFromEnd(struct Node** headRef);
void deleteFromPosition(struct Node** headRef, int position);
void traverseList(struct Node* head);

int main() {
    struct Node* head = NULL; // Initializing an empty list
    int choice, value, position;

    while (1) {
        printf("\n*** Singly Linked List Operations ***\n");
        printf("1. Insert at Beginning\n");
        printf("2. Insert at End\n");
        printf("3. Insert at Position\n");
        printf("4. Delete from Beginning\n");
        printf("5. Delete from End\n");
        printf("6. Delete from Position\n");
        printf("7. Traversal (Display List)\n");
        printf("8. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("Enter value to insert: ");
                scanf("%d", &value);
                insertAtBeginning(&head, value);
                break;
            case 2:
                printf("Enter value to insert: ");
                scanf("%d", &value);
                insertAtEnd(&head, value);
                break;
            case 3:
                printf("Enter value to insert: ");
                scanf("%d", &value);
                printf("Enter position (1-based index): ");
                scanf("%d", &position);
                insertAtPosition(&head, value, position);
                break;
            case 4:
                deleteFromBeginning(&head);
                break;
            case 5:
                deleteFromEnd(&head);
                break;
            case 6:
                printf("Enter position to delete (1-based index): ");
                scanf("%d", &position);
                deleteFromPosition(&head, position);
                break;
            case 7:
                traverseList(head);
                break;
            case 8:
                printf("Exiting program.\n");
                exit(0);
            default:
                printf("Invalid choice! Please select a valid option.\n");
        }
    }
    return 0;
}

// i) Creation: Utility function to allocate and create a new node
struct Node* createNode(int value) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    if (newNode == NULL) {
        printf("Memory allocation failed!\n");
        exit(1);
    }
    newNode->data = value;
    newNode->next = NULL;
    return newNode;
}

// ii) Insertion: Insert at the front of the list
void insertAtBeginning(struct Node** headRef, int value) {
    struct Node* newNode = createNode(value);
    newNode->next = *headRef;
    *headRef = newNode;
    printf("Inserted %d at the beginning.\n", value);
}

// ii) Insertion: Insert at the tail of the list
void insertAtEnd(struct Node** headRef, int value) {
    struct Node* newNode = createNode(value);
    
    // If list is empty, new node becomes the head
    if (*headRef == NULL) {
        *headRef = newNode;
        printf("Inserted %d as the first node.\n", value);
        return;
    }

    struct Node* temp = *headRef;
    while (temp->next != NULL) {
        temp = temp->next;
    }
    temp->next = newNode;
    printf("Inserted %d at the end.\n", value);
}

// ii) Insertion: Insert at a specific 1-based index position
void insertAtPosition(struct Node** headRef, int value, int position) {
    if (position < 1) {
        printf("Invalid position! Position must be >= 1.\n");
        return;
    }

    if (position == 1) {
        insertAtBeginning(headRef, value);
        return;
    }

    struct Node* temp = *headRef;
    // Traverse to the node right before the targeted position
    for (int i = 1; temp != NULL && i < position - 1; i++) {
        temp = temp->next;
    }

    if (temp == NULL) {
        printf("The position is greater than the size of the list!\n");
    } else {
        struct Node* newNode = createNode(value);
        newNode->next = temp->next;
        temp->next = newNode;
        printf("Inserted %d at position %d.\n", value, position);
    }
}

// iii) Deletion: Delete the first node
void deleteFromBeginning(struct Node** headRef) {
    if (*headRef == NULL) {
        printf("List is empty! Nothing to delete.\n");
        return;
    }

    struct Node* temp = *headRef;
    *headRef = (*headRef)->next;
    printf("Deleted %d from the beginning.\n", temp->data);
    free(temp); // Free allocated memory
}

// iii) Deletion: Delete the last node
void deleteFromEnd(struct Node** headRef) {
    if (*headRef == NULL) {
        printf("List is empty! Nothing to delete.\n");
        return;
    }

    struct Node* temp = *headRef;

    // Edge case: Only one node in the list
    if (temp->next == NULL) {
        printf("Deleted %d from the end.\n", temp->data);
        free(temp);
        *headRef = NULL;
        return;
    }

    // Traverse to the second-to-last node
    while (temp->next->next != NULL) {
        temp = temp->next;
    }

    struct Node* lastNode = temp->next;
    temp->next = NULL;
    printf("Deleted %d from the end.\n", lastNode->data);
    free(lastNode);
}

// iii) Deletion: Delete a node at a specific 1-based index position
void deleteFromPosition(struct Node** headRef, int position) {
    if (*headRef == NULL) {
        printf("List is empty! Nothing to delete.\n");
        return;
    }

    if (position < 1) {
        printf("Invalid position! Position must be >= 1.\n");
        return;
    }

    if (position == 1) {
        deleteFromBeginning(headRef);
        return;
    }

    struct Node* temp = *headRef;
    // Traverse to the node right before the targeted position
    for (int i = 1; temp != NULL && i < position - 1; i++) {
        temp = temp->next;
    }

    // Check if the node to be deleted exists
    if (temp == NULL || temp->next == NULL) {
        printf("Position out of bounds!\n");
    } else {
        struct Node* nodeToDelete = temp->next;
        temp->next = temp->next->next;
        printf("Deleted %d from position %d.\n", nodeToDelete->data, position);
        free(nodeToDelete);
    }
}

// iv) Traversal: Display the data items sequentially
void traverseList(struct Node* head) {
    if (head == NULL) {
        printf("List is empty!\n");
        return;
    }

    struct Node* temp = head;
    printf("Linked List: ");
    while (temp != NULL) {
        printf("%d -> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");
}
```


UNIT - I 
Introduction to Data Structures, abstract data types, 
Linear list – singly linked list implementation, insertion, deletion and searching operations on linear list, Stacks- Operations, array and linked 
representations of stacks, stack applications, Queues- operations, array and linked representations. 

UNIT - II 
Dictionaries: linear list representation, skip list representation, operations - insertion, deletion and 
searching. 
Hash Table Representation: hash functions, collision resolution-separate chaining, open addressing-
linear probing, quadratic probing, double hashing, rehashing, extendible hashing. 

UNIT - III 
Search Trees: Binary Search Trees, Definition, Implementation, Operations- Searching, Insertion and 
Deletion, B- Trees, B+ Trees, AVL Trees, Definition, Height of an AVL Tree, Operations – Insertion, 
Deletion and Searching, Red –Black, Splay Trees. 

UNIT - IV 
Graphs: Graph Implementation Methods. Graph Traversal Methods. 
Sorting: Quick Sort, Heap Sort, External Sorting- Model for external sorting, Merge Sort. 
 
UNIT - V 
Pattern Matching and Tries: Pattern matching algorithms-Brute force, the Boyer –Moore algorithm, the 
Knuth-Morris-Pratt algorithm, Standard Tries, Compressed Tries, Suffix tries.

List of Experiments: 

2. Write a program that uses functions to perform the following operations on doubly linked 
list.: 
 i) Creation ii) Insertion iii) Deletion iv) Traversal 

3. Write a program that uses functions to perform the following operations on circular linked 
list.: 
 i) Creation ii) Insertion iii) Deletion iv) Traversal 

4. Write a program that implement stack (its operations) using 
 i) Arrays ii) Pointers 



5. Write a program that implement Queue (its operations) using 
 i) Arrays ii) Pointers 



6. Write a program that implements the following sorting methods to sort a given list of integers in ascending order 
 i) Quick sort ii) Heap sort iii) Merge sort 


7. Write a program to implement the tree traversal methods( Recursive and Non Recursive). 



8. Write a program to implement 
i) Binary Search tree ii) B Trees iii) B+ Trees iv) AVL 
trees v) Red - Black trees 




9. Write a program to implement the graph traversal methods. 


**10. Implement a Pattern matching algorithms using Boyer- Moore, Knuth-Morris-Pratt**

Here are the implementations of the Boyer-Moore and Knuth-Morris-Pratt (KMP) pattern matching algorithms in Python.

```python
1. Knuth-Morris-Pratt (KMP) Algorithm

The KMP algorithm optimizes string matching by avoiding redundant comparisons. It uses a Longest Prefix Suffix (LPS) array to determine how many characters can be skipped when a mismatch occurs.
python
def compute_lps_array(pattern):
    """Precomputes the Longest Prefix Suffix (LPS) array."""
    m = len(pattern)
    lps = [0] * m
    length = 0  # Length of the previous longest prefix suffix
    i = 1

    while i < m:
        if pattern[i] == pattern[length]:
            length += 1
            lps[i] = length
            i += 1
        else:
            if length != 0:
                length = lps[length - 1]
            else:
                lps[i] = 0
                i += 1
    return lps

def kmp_search(text, pattern):
    """Performs string matching using the KMP algorithm."""
    n = len(text)
    m = len(pattern)
    
    if m == 0:
        return []

    lps = compute_lps_array(pattern)
    matches = []
    i = 0  # Index for text
    j = 0  # Index for pattern

    while i < n:
        if pattern[j] == text[i]:
            i += 1
            j += 1

        if j == m:
            matches.append(i - j)  # Found a match at index (i - j)
            j = lps[j - 1]
        elif i < n and pattern[j] != text[i]:
            if j != 0:
                j = lps[j - 1]
            else:
                i += 1
                
    return matches

# Example Usage:
text_sample = "ABABDABACDABABCABAB"
pattern_sample = "ABABCABAB"
print(f"KMP Match Indices: {kmp_search(text_sample, pattern_sample)}")
Use code with caution.

2. Boyer-Moore Algorithm (Bad Character Heuristic)

The Boyer-Moore algorithm processes the pattern from right to left. When a mismatch occurs, it shifts the pattern based on the Bad Character Heuristic, skipping multiple alignments at once.
python
def build_bad_char_table(pattern):
    """Creates a lookup table containing the last occurrence of each character."""
    bad_char = {}
    m = len(pattern)
    
    for i in range(m):
        bad_char[pattern[i]] = i
        
    return bad_char

def boyer_moore_search(text, pattern):
    """Performs string matching using the Boyer-Moore Bad Character Heuristic."""
    n = len(text)
    m = len(pattern)
    
    if m == 0:
        return []

    bad_char = build_bad_char_table(pattern)
    matches = []
    shift = 0

    while shift <= (n - m):
        j = m - 1

        # Check the pattern from right to left
        while j >= 0 and pattern[j] == text[shift + j]:
            j -= 1

        if j < 0:
            # Pattern matches successfully
            matches.append(shift)
            # Shift the pattern so that the next character in text aligns with its last occurrence in pattern
            shift += (m - bad_char.get(text[shift + m], -1)) if (shift + m < n) else 1
        else:
            # Mismatch occurred at pattern[j]
            actual_char = text[shift + j]
            # Max ensures we don't shift backwards
            shift += max(1, j - bad_char.get(actual_char, -1))

    return matches

# Example Usage:
text_sample = "ABAAABCDABC"
pattern_sample = "ABC"
print(f"Boyer-Moore Match Indices: {boyer_moore_search(text_sample, pattern_sample)}")
Use code with caution.
```

Comparison of Efficiencies
Metric	Knuth-Morris-Pratt (KMP)	Boyer-Moore (Bad Character)
Search Direction	Left to Right	Right to Left
Preprocessing Time	O(M)	\(O(M + \Sigma)\) (Σ = alphabet size)
Worst-case Time	O(N)	\(O(N \cdot M)\)
Best-case Time	O(N)	O(N / M)
Ideal For	Sequential streams or small alphabet sets (e.g., Binary)	Large alphabets and natural text searches (e.g., text editors)

Would you like me to add the Good Suffix Heuristic optimization to the Boyer-Moore code, or would you like to explore Rabin-Karp as a structural alternative?



