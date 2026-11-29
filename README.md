<div align="center">

# MODY UNIVERSITY OF SCIENCE AND TECHNOLOGY

## School of Engineering and Technology

<br>

<img width="154" height="157" alt="Mody_University_logo" src="https://github.com/user-attachments/assets/11e32514-7869-4f2d-afc9-b45171b58488" />


<br>

# PYTHON PROGRAMMING LAB

### LAB RECORD

<br><br>

**Student Name:** Harshita Garg
**Enrollment Number:** 240042

<br>

**Faculty Name:** Dr. P. K. Bishnoi

<br><br>

**Mody University of Science and Technology**
**School of Engineering and Technology**
Lakshmangarh, Rajasthan

</div>

---

<div style="page-break-after: always;"></div>


# INDEX

<table style="width:100%; border-collapse:collapse;">
  <tr>
    <th style="width:10%;">S. No.</th>
    <th style="width:65%;">Program</th>
    <th style="width:25%;">Link</th>
  </tr>

  <tr>
    <td>1</td>
    <td>Finding Execution Time</td>
    <td><a href="#program-1-finding-execution-time">Program 1</a></td>
  </tr>
  <tr>
    <td>2</td>
    <td>Finding Memory Used</td>
    <td><a href="#program-2-finding-memory-used">Program 2</a></td>
  </tr>
  <tr>
    <td>3</td>
    <td>Creating Graph</td>
    <td><a href="#program-3-creating-graph">Program 3</a></td>
  </tr>
  <tr>
    <td>4</td>
    <td>Multiple Graph</td>
    <td><a href="#program-4-multiple-graph">Program 4</a></td>
  </tr>
   <tr>
    <td>5</td>
    <td>Illustrate Undirected Graph</td>
    <td><a href="#program-5-illustrate-undirected-graph">Program 5</a></td>
  </tr>
   <tr>
    <td>6</td>
    <td>Illustrate Directed Graph</td>
    <td><a href="#program-6-illustrate-directed-graph">Program 6</a></td>
  </tr>
  <tr>
    <td>7</td>
    <td>Illustrate Undirected Weighted Graph</td>
    <td><a href="#program-7-illustrate-undirected-weighted-graph">Program 7</a></td>
  </tr>
  <tr>
    <td>8</td>
    <td>Illustrate Directed Weighted Graph</td>
    <td><a href="#program-8-illustrate-directed-weighted-graph">Program 8</a></td>
  </tr>
   <tr>
    <td>9</td>
    <td>Implementing BFS</td>
    <td><a href="#program-9-implementing-bfs">Program 9</a></td>
  </tr>
   <tr>
    <td>10</td>
    <td>Implementing DFS</td>
    <td><a href="#program-10-implementing-dfs">Program 10</a></td>
  </tr>
  <tr>
    <td>11</td>
    <td>Implementing Dijkstra Function</td>
    <td><a href="#program-11-implementing-dijkstra-function">Program 11</a></td>
  </tr>
  <tr>
    <td>12</td>
    <td>Implementing Bell-Man Ford</td>
    <td><a href="#program-12-implementing-bell-man-ford">Program 12</a></td>
  </tr>
   <tr>
    <td>13</td>
    <td>Dynamic Programming</td>
    <td><a href="#program-13-dynamic-programming">Program 13</a></td>
  </tr>
    <tr>
    <td>14</td>
    <td>Recursion</td>
    <td><a href="#program-14-recursion">Program 14</a></td>
  </tr>
  <tr>
    <td>15</td>
    <td>Addition of Two Numbers</td>
    <td><a href="#program-15-addition-of-two-numbers">Program 15</a></td>
  </tr>
  <tr>
    <td>16</td>
    <td>Largest of Three Numbers</td>
    <td><a href="#program-16-largest-of-three-numbers">Program 16</a></td>
  </tr>
   <tr>
    <td>17</td>
    <td>Factorial of a Number</td>
    <td><a href="#program-17-factorial-of-a-number">Program 17</a></td>
  </tr>
  <tr>
    <td>18</td>
    <td>Prime Number Check</td>
    <td><a href="#program-18-prime-number-check">Program 18</a></td>
  </tr>
    <tr>
    <td>19</td>
    <td>Fibonacci Series</td>
    <td><a href="#program-19-fibonacci-series">Program 19</a></td>
  </tr>
   <tr>
    <td>20</td>
    <td>Bubble Sort</td>
    <td><a href="#program-20-bubble-sort">Program 20</a></td>
  </tr>
   <tr>
    <td>21</td>
    <td>Selection Sort</td>
    <td><a href="#program-21-selection-sort">Program 21</a></td>
  </tr>
   <tr>
    <td>22</td>
    <td>Insertion Sort</td>
    <td><a href="#program-22-insertion-sort">Program 22</a></td>
  </tr>
   <tr>
    <td>23</td>
    <td>Merge Sort</td>
    <td><a href="#program-23-merge-sort">Program 23</a></td>
  </tr>
  <tr>
    <td>24</td>
    <td>Quick Sort</td>
    <td><a href="#program-24-quick-sort">Program 24</a></td>
  </tr>
  <tr>
    <td>25</td>
    <td>Linear Search</td>
    <td><a href="#program-25-linear-search">Program 25</a></td>
  </tr>
   <tr>
    <td>26</td>
    <td>Binary Search</td>
    <td><a href="#program-26-binary-search">Program 26</a></td>
  </tr>
  <tr>
    <td>27</td>
    <td>Kruskal's Algorithm</td>
    <td><a href="#program-27-kruskal-algorithm">Program 27</a></td>
  </tr>
   <tr>
    <td>28</td>
    <td>Prim's Algorithm</td>
    <td><a href="#program-28-prims-algorithm">Program 28</a></td>
  </tr>
  <tr>
    <td>29</td>
    <td>Fractional Knapsack using Greedy Algorithm</td>
    <td><a href="#program-29-fractional-knapsack-using-greedy-algorithm">Program 29</a></td>
  </tr>
</table>


---

<div style="page-break-after: always;"></div>

# Program 1: Finding Execution Time

## Aim

To write a Python program to find the time of execution.
## Program

```python
import time

start = time.time()

# Program
for i in range(1000000):
    pass

end = time.time()

print("Execution Time:", end - start, "seconds")
```

## Sample Output

<img width="442" height="173" alt="image" src="https://github.com/user-attachments/assets/7b2ba5f4-c0cc-44b2-9d1b-fe6f34b55b50" />


[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 2: Finding Memory Used

## Aim

To write a Python program to find the memory used.
## Program

```python
import tracemalloc

tracemalloc.start()

# Program
a = [i for i in range(100000)]

current, peak = tracemalloc.get_traced_memory()

print("Current Memory:", current, "bytes")
print("Peak Memory:", peak, "bytes")

tracemalloc.stop()
```

## Sample Output

<img width="325" height="166" alt="image" src="https://github.com/user-attachments/assets/dce33956-e66c-461c-833d-67c2ac1ba4b7" />


[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 3: Creating Graph
## Aim

To write a Python program to create a graph.
## Program

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")

            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")

            print()


# Create graph
g = Graph()

# Add nodes
n1 = g.add_node(1)
n2 = g.add_node(2)
n3 = g.add_node(3)
n4 = g.add_node(4)

# Add edges
g.add_edge(n1, n2)
g.add_edge(n1, n3)
g.add_edge(n2, n4)
g.add_edge(n3, n4)

# Display graph
g.print_graph()
```

## Sample Output

<img width="213" height="170" alt="image" src="https://github.com/user-attachments/assets/84144f74-0662-4d56-a3dc-b0310f852066" />


[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 4: Multiple Graph

## Aim

To write a Python program to create multiple graph.
## Program

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()


# First Graph
g1 = Graph()

n1 = g1.add_node(1)
n2 = g1.add_node(2)
n3 = g1.add_node(3)

g1.add_edge(n1, n2)
g1.add_edge(n2, n3)

# Second Graph
g2 = Graph()

n4 = g2.add_node(4)
n5 = g2.add_node(5)
n6 = g2.add_node(6)

g2.add_edge(n4, n5)
g2.add_edge(n4, n6)

# Third Graph
g3 = Graph()

n7 = g3.add_node(7)
n8 = g3.add_node(8)
n9 = g3.add_node(9)

g3.add_edge(n7, n8)
g3.add_edge(n8, n9)
g3.add_edge(n7, n9)


# Print all graphs
print("First Graph:")
g1.print_graph()

print("\nSecond Graph:")
g2.print_graph()

print("\nThird Graph:")
g3.print_graph()
```

## Sample Output

<img width="364" height="385" alt="image" src="https://github.com/user-attachments/assets/561ff081-88de-43bb-808e-61f77ca1d619" />


[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 5: Illustrate Undirected Graph

## Aim

To write a Python program to illustrate undirected graph.
## Program

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        # Undirected edge: connection in both directions
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()


# Create an undirected graph
g = Graph()

# Add vertices
a = g.add_node("A")
b = g.add_node("B")
c = g.add_node("C")
d = g.add_node("D")

# Add undirected edges
g.add_edge(a, b)
g.add_edge(a, c)
g.add_edge(b, d)
g.add_edge(c, d)

# Display the graph
print("Undirected Graph:")
g.print_graph()
```

## Sample Output

<img width="218" height="196" alt="image" src="https://github.com/user-attachments/assets/5ddec05b-38b3-411b-97e4-1f96bfdab2b1" />


[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 6: Illustrate Directed Graph

## Aim

To write a Python program to illustrate directed graph.
## Program

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        # Directed edge: node1 -> node2
        node1.neighbors.append(node2)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()


# Create a directed graph
g = Graph()

# Add vertices
a = g.add_node("A")
b = g.add_node("B")
c = g.add_node("C")
d = g.add_node("D")

# Add directed edges
g.add_edge(a, b)
g.add_edge(a, c)
g.add_edge(b, d)
g.add_edge(c, d)

# Display the graph
print("Directed Graph:")
g.print_graph()
```

## Sample Output

<img width="200" height="187" alt="image" src="https://github.com/user-attachments/assets/73495d5b-1ad9-4eaf-9dde-39702ea1bd3c" />


[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 7: Illustrate Undirected Weighted Graph

## Aim

To write a Python program to illustrate undirected weighted graph.
## Program

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        # Undirected weighted edge
        node1.neighbors.append((node2, weight))
        node2.neighbors.append((node1, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"({neighbor.data}, weight={weight})", end=" ")
            print()


# Create an undirected weighted graph
g = Graph()

# Add vertices
a = g.add_node("A")
b = g.add_node("B")
c = g.add_node("C")
d = g.add_node("D")

# Add edges with weights
g.add_edge(a, b, 10)
g.add_edge(a, c, 20)
g.add_edge(b, d, 30)
g.add_edge(c, d, 40)

# Display the graph
print("Undirected Weighted Graph:")
g.print_graph()
```

## Sample Output

<img width="332" height="207" alt="image" src="https://github.com/user-attachments/assets/7a719581-81a7-49dc-afdb-db02993b7d48" />


[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 8: Illustrate Directed Weighted Graph

## Aim

To write a Python program to illustrate directed weighted graph.
## Program

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        # Directed weighted edge
        node1.neighbors.append((node2, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"({neighbor.data}, weight={weight})", end=" ")
            print()


# Create a directed weighted graph
g = Graph()

# Add vertices
a = g.add_node("A")
b = g.add_node("B")
c = g.add_node("C")
d = g.add_node("D")

# Add directed edges with weights
g.add_edge(a, b, 10)
g.add_edge(a, c, 20)
g.add_edge(b, d, 30)
g.add_edge(c, d, 40)

# Display the graph
print("Directed Weighted Graph:")
g.print_graph()
```

## Sample Output

<img width="327" height="186" alt="image" src="https://github.com/user-attachments/assets/699d936e-8b94-4572-97c6-2bb519d0d508" />


[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 9: Implementing BFS

## Aim

To write a Python program to implement BFS.
## Program

```python
from collections import deque

def bfs(graph, start):
    visited = set()
    queue = deque([start])

    while queue:
        node = queue.popleft()

        if node not in visited:
            print(node, end=" ")
            visited.add(node)

            for neighbor in graph[node]:
                if neighbor not in visited:
                    queue.append(neighbor)


# Graph representation using adjacency list
graph = {
    'A': ['B', 'C'],
    'B': ['D', 'E'],
    'C': ['F'],
    'D': [],
    'E': ['F'],
    'F': []
}

print("BFS Traversal:")
bfs(graph, 'A')
```

## Sample Output

<img width="191" height="98" alt="image" src="https://github.com/user-attachments/assets/00c13d31-9727-4660-9a76-6cc0a321cf28" />


[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 10: Implementing DFS

## Aim

To write a Python program to implement DFS.
## Program

```python
def dfs(graph, start, visited=None):
    if visited is None:
        visited = set()

    if start not in visited:
        print(start, end=" ")
        visited.add(start)

        for neighbor in graph[start]:
            dfs(graph, neighbor, visited)


# Graph representation using adjacency list
graph = {
    'A': ['B', 'C'],
    'B': ['D', 'E'],
    'C': ['F'],
    'D': [],
    'E': ['F'],
    'F': []
}

print("DFS Traversal:")
dfs(graph, 'A')
```

## Sample Output

<img width="149" height="113" alt="image" src="https://github.com/user-attachments/assets/34dcd450-7592-436c-b88e-5a34624077f5" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 11: Implementing Dijkstra Function

## Aim

To write a Python program to implement Dijkstra Function.
## Program

```python
import heapq

def dijkstra(graph, start):
    distances = {node: float('inf') for node in graph}
    distances[start] = 0

    priority_queue = [(0, start)]

    while priority_queue:
        current_distance, current_node = heapq.heappop(priority_queue)

        if current_distance > distances[current_node]:
            continue

        for neighbor, weight in graph[current_node]:
            distance = current_distance + weight

            if distance < distances[neighbor]:
                distances[neighbor] = distance
                heapq.heappush(priority_queue, (distance, neighbor))

    return distances


# Weighted graph
graph = {
    'A': [('B', 4), ('C', 1)],
    'B': [('A', 4), ('C', 2), ('D', 5)],
    'C': [('A', 1), ('B', 2), ('D', 8), ('E', 10)],
    'D': [('B', 5), ('C', 8), ('E', 2)],
    'E': [('C', 10), ('D', 2)]
}

source = 'A'

result = dijkstra(graph, source)

print("Shortest distances from source", source)

for node, distance in result.items():
    print(node, ":", distance)
```

## Sample Output

<img width="234" height="153" alt="image" src="https://github.com/user-attachments/assets/b6f1c08a-886c-4e57-ae40-0760744cb0d1" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 12: Implementing Bell-Man Ford

## Aim

To write a Python program to implement Bell-Man Ford.
## Program

```python
def bellman_ford(vertices, edges, source):
    distance = [float('inf')] * vertices
    distance[source] = 0

    # Relax all edges V-1 times
    for i in range(vertices - 1):
        for u, v, w in edges:
            if distance[u] != float('inf') and distance[u] + w < distance[v]:
                distance[v] = distance[u] + w

    # Check for negative weight cycle
    for u, v, w in edges:
        if distance[u] != float('inf') and distance[u] + w < distance[v]:
            print("Negative weight cycle detected!")
            return

    # Print shortest distances
    print("Shortest distances from source:", source)
    for i in range(vertices):
        print("Vertex", i, ":", distance[i])


# Number of vertices
vertices = 5

# Edges: (source, destination, weight)
edges = [
    (0, 1, -1),
    (0, 2, 4),
    (1, 2, 3),
    (1, 3, 2),
    (1, 4, 2),
    (3, 2, 5),
    (3, 1, 1),
    (4, 3, -3)
]

# Starting vertex
source = 0

bellman_ford(vertices, edges, source)
```

## Sample Output

<img width="245" height="148" alt="image" src="https://github.com/user-attachments/assets/0383b378-9a3d-4260-be96-54e298a15883" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 13: Dynamic Programming
## Aim

To write a Python program to implement dynamic programming.
## Program

```python
def fibonacci(n):
    dp = [0] * (n + 1)

    dp[0] = 0
    if n >= 1:
        dp[1] = 1

    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]

    return dp[n]


n = int(input("Enter number: "))

print("Fibonacci number:", fibonacci(n))
```

## Sample Output

<img width="173" height="102" alt="image" src="https://github.com/user-attachments/assets/cd79bfa6-784f-41cc-a35c-6a587dcf827d" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 14: Recursion
## Aim

To write a Python program to implement recursion.
## Program

```python
def factorial(n):
    if n == 0 or n == 1:
        return 1
    else:
        return n * factorial(n - 1)


n = int(input("Enter a number: "))

print("Factorial of", n, "is", factorial(n))
```

## Sample Output

<img width="191" height="92" alt="image" src="https://github.com/user-attachments/assets/059de4d7-dcfe-4137-9e06-71472b45eaba" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 15: Addition of two numbers.
## Aim

To write a Python program to implement addition of two numbers.
## Program

```python
def add(a, b):
    if b == 0:
        return a
    else:
        return add(a + 1, b - 1)

num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))

result = add(num1, num2)

print("Sum =", result)
```

## Sample Output

<img width="194" height="122" alt="image" src="https://github.com/user-attachments/assets/1064392b-e8f1-46e5-8a2a-4a0453555d01" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 16: Largest of three numbers.
## Aim

To write a Python program to implement largest of three numbers.
## Program

```python
def largest(a, b, c):
    if a >= b and a >= c:
        return a
    elif b >= a and b >= c:
        return b
    else:
        return c

num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))
num3 = int(input("Enter third number: "))

result = largest(num1, num2, num3)

print("Largest number is:", result)
```

## Sample Output

<img width="168" height="130" alt="image" src="https://github.com/user-attachments/assets/0a16d803-2b27-4d24-b381-dad98a68b364" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 17: Factorial of a number.
## Aim

To write a Python program to implement factorial of a number.
## Program

```python
def factorial(n):
    if n == 0 or n == 1:
        return 1
    else:
        return n * factorial(n - 1)

num = int(input("Enter a number: "))

if num < 0:
    print("Factorial is not defined for negative numbers")
else:
    print("Factorial of", num, "is", factorial(num))
```

## Sample Output

<img width="167" height="97" alt="image" src="https://github.com/user-attachments/assets/8c178f09-faaf-4926-9d69-586bf99ff3c6" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 18: Prime number check.
## Aim

To write a Python program to implement prime number check.
## Program

```python
def is_prime(n, i=2):
    if n <= 1:
        return False
    if i * i > n:
        return True
    if n % i == 0:
        return False
    return is_prime(n, i + 1)


num = int(input("Enter a number: "))

if is_prime(num):
    print(num, "is a Prime Number")
else:
    print(num, "is not a Prime Number")
```

## Sample Output

<img width="166" height="102" alt="image" src="https://github.com/user-attachments/assets/fcfd647e-41dc-4f12-b49e-68e1ce2b4160" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 19: Fibonacci Series.
## Aim

To write a Python program to implement fibonacci series.
## Program

```python
def fibonacci(n):
    if n <= 1:
        return n
    else:
        return fibonacci(n - 1) + fibonacci(n - 2)


num = int(input("Enter number of terms: "))

print("Fibonacci Series:")

for i in range(num):
    print(fibonacci(i), end=" ")
```

## Sample Output

<img width="182" height="104" alt="image" src="https://github.com/user-attachments/assets/35173b4e-26ae-43e8-b54c-bb732567bebd" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 20: Bubble Sort.
## Aim

To write a Python program to implement bubble sort.
## Program

```python
def bubble_sort(arr):
    n = len(arr)

    for i in range(n):
        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]

    return arr


arr = list(map(int, input("Enter numbers separated by space: ").split()))

print("Sorted array:", bubble_sort(arr))
```

## Sample Output

<img width="320" height="98" alt="image" src="https://github.com/user-attachments/assets/f766f868-4f54-4ebc-a9e9-217644b24e7c" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 21: Selection Sort.
## Aim

To write a Python program to implement selection sort.
## Program

```python
def selection_sort(arr):
    n = len(arr)

    for i in range(n):
        min_index = i

        for j in range(i + 1, n):
            if arr[j] < arr[min_index]:
                min_index = j

        arr[i], arr[min_index] = arr[min_index], arr[i]

    return arr


arr = list(map(int, input("Enter numbers separated by space: ").split()))

print("Sorted array:", selection_sort(arr))
```

## Sample Output

<img width="335" height="92" alt="image" src="https://github.com/user-attachments/assets/ec33a3e3-42ac-4ad6-b9bf-326aeed21c69" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 22: Insertion Sort.
## Aim

To write a Python program to implement insertion sort.
## Program

```python
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1

        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j = j - 1

        arr[j + 1] = key

    return arr


arr = list(map(int, input("Enter numbers separated by space: ").split()))

print("Sorted array:", insertion_sort(arr))
```

## Sample Output

<img width="326" height="101" alt="image" src="https://github.com/user-attachments/assets/f15a45c0-ebff-4658-9f5c-4ffe53049d89" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 23: Merge Sort.
## Aim

To write a Python program to implement merge sort.
## Program

```python
def merge_sort(arr):
    if len(arr) > 1:
        mid = len(arr) // 2

        left = arr[:mid]
        right = arr[mid:]

        merge_sort(left)
        merge_sort(right)

        i = j = k = 0

        while i < len(left) and j < len(right):
            if left[i] < right[j]:
                arr[k] = left[i]
                i += 1
            else:
                arr[k] = right[j]
                j += 1
            k += 1

        while i < len(left):
            arr[k] = left[i]
            i += 1
            k += 1

        while j < len(right):
            arr[k] = right[j]
            j += 1
            k += 1

    return arr


arr = list(map(int, input("Enter numbers separated by space: ").split()))

print("Sorted array:", merge_sort(arr))
```

## Sample Output

<img width="308" height="95" alt="image" src="https://github.com/user-attachments/assets/fbf4078e-3c33-4fe2-a382-9c6f22624f8f" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 24: Quick Sort.
## Aim

To write a Python program to implement quick sort.
## Program

```python
def quick_sort(arr):
    if len(arr) <= 1:
        return arr

    pivot = arr[0]

    left = [x for x in arr[1:] if x <= pivot]
    right = [x for x in arr[1:] if x > pivot]

    return quick_sort(left) + [pivot] + quick_sort(right)


arr = list(map(int, input("Enter numbers separated by space: ").split()))

print("Sorted array:", quick_sort(arr))
```

## Sample Output

<img width="303" height="101" alt="image" src="https://github.com/user-attachments/assets/dd2c281c-4368-4656-b306-799f2789b56d" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 25: Linear Search.
## Aim

To write a Python program to implement linear search.
## Program

```python
arr = list(map(int, input("Enter array elements: ").split()))
key = int(input("Enter element to search: "))

for i in range(len(arr)):
    if arr[i] == key:
        print("Element found at index", i)
        break
else:
    print("Element not found")
```

## Sample Output

<img width="259" height="108" alt="image" src="https://github.com/user-attachments/assets/c786a7a1-0857-4dd2-9ee7-2f5572c5c391" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 26: Binary Search.
## Aim

To write a Python program to implement binary search.
## Program

```python
def binary_search(arr, key):
    low = 0
    high = len(arr) - 1

    while low <= high:
        mid = (low + high) // 2

        if arr[mid] == key:
            return mid
        elif arr[mid] < key:
            low = mid + 1
        else:
            high = mid - 1

    return -1


arr = list(map(int, input("Enter sorted numbers separated by space: ").split()))

key = int(input("Enter element to search: "))

result = binary_search(arr, key)

if result != -1:
    print("Element found at index:", result)
else:
    print("Element not found")
```

## Sample Output

<img width="347" height="131" alt="image" src="https://github.com/user-attachments/assets/8b490183-c63e-4e4c-a782-b2c9bedec000" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 27: Kruskal's Algorithm.
## Aim

To write a Python program to implement kruskal's algorithm.
## Program

```python
def find(parent, i):
    if parent[i] == i:
        return i
    return find(parent, parent[i])


def union(parent, rank, x, y):
    root_x = find(parent, x)
    root_y = find(parent, y)

    if rank[root_x] < rank[root_y]:
        parent[root_x] = root_y
    elif rank[root_x] > rank[root_y]:
        parent[root_y] = root_x
    else:
        parent[root_y] = root_x
        rank[root_x] += 1


def kruskal(vertices, edges):
    edges.sort(key=lambda x: x[2])

    parent = [i for i in range(vertices)]
    rank = [0] * vertices

    mst = []
    total_cost = 0

    for u, v, weight in edges:
        x = find(parent, u)
        y = find(parent, v)

        if x != y:
            mst.append((u, v, weight))
            total_cost += weight
            union(parent, rank, x, y)

    print("Edges in Minimum Spanning Tree:")
    for u, v, weight in mst:
        print(u, "-", v, ":", weight)

    print("Total Minimum Cost:", total_cost)


# Number of vertices
vertices = 4

# Edges: (source, destination, weight)
edges = [
    (0, 1, 10),
    (0, 2, 6),
    (0, 3, 5),
    (1, 3, 15),
    (2, 3, 4)
]

kruskal(vertices, edges)
```

## Sample Output

<img width="222" height="148" alt="image" src="https://github.com/user-attachments/assets/17208910-ba75-4740-a144-b4ff9f78e2db" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 28: Prim's Algorithm.
## Aim

To write a Python program to implement prim's algorithm.
## Program

```python
import heapq

def prim(graph, start):
    visited = set()
    min_heap = [(0, start, -1)]

    total_cost = 0

    print("Edges in Minimum Spanning Tree:")

    while min_heap:
        weight, node, parent = heapq.heappop(min_heap)

        if node in visited:
            continue

        visited.add(node)
        total_cost += weight

        if parent != -1:
            print(parent, "-", node, ":", weight)

        for neighbor, edge_weight in graph[node]:
            if neighbor not in visited:
                heapq.heappush(min_heap, (edge_weight, neighbor, node))

    if len(visited) != len(graph):
        print("Graph is disconnected!")
        return

    print("Total Minimum Cost:", total_cost)


# Weighted undirected graph
graph = {
    0: [(1, 10), (2, 6), (3, 5)],
    1: [(0, 10), (3, 15)],
    2: [(0, 6), (3, 4)],
    3: [(0, 5), (1, 15), (2, 4)]
}

prim(graph, 0)
```

## Sample Output

<img width="245" height="136" alt="image" src="https://github.com/user-attachments/assets/9b71c4fd-7726-49fe-ba24-1c56efdc0ee5" />

[Back to Index](#index)

---
<div style="page-break-after: always;"></div>

# Program 29: Fractional Knapsack using Greedy Algorithm.
## Aim

To write a Python program to implement fractional knapsack using greedy algorithm.
## Program

```python
def fractional_knapsack(capacity, items):
    items.sort(key=lambda x: x[1] / x[0], reverse=True)

    total_profit = 0

    for weight, profit in items:
        if capacity >= weight:
            capacity -= weight
            total_profit += profit
        else:
            fraction = capacity / weight
            total_profit += profit * fraction
            capacity = 0
            break

    return total_profit


# Items: (weight, profit)
items = [
    (10, 60),
    (20, 100),
    (30, 120)
]

capacity = 50

max_profit = fractional_knapsack(capacity, items)

print("Maximum Profit:", max_profit)
```

## Sample Output

<img width="167" height="70" alt="image" src="https://github.com/user-attachments/assets/f4814c4d-7e03-48a8-8158-fccc1c9c5855" />


[Back to Index](#index)

---
