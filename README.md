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
    <td>Addition of two numbers</td>
    <td><a href="#program-15-addition-of-two-numbers">Program 15</a></td>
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
