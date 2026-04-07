**Graph General**

Number of Islands

The "Number of Islands" problem on LeetCode (Problem #200) can be solved using Depth-First Search (DFS), Breadth-First Search (BFS), or Union-Find. The most common and efficient approach is DFS or BFS, both running in O(m·n) time, where m and n are the grid dimensions.

🔑 Problem Recap
Input: A 2D grid of '1' (land) and '0' (water).

Output: Number of islands (groups of connected '1's).

Connectivity: Only horizontal and vertical (not diagonal).

Key Takeaways
DFS is the most straightforward solution.

BFS is safer in Python for large grids (avoids recursion depth errors).

Union-Find is elegant but overkill for this problem.


```python

DFS Solution

class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        if not grid:
            return 0

        rows, cols = len(grid), len(grid[0])
        visited = set()

        def dfs(r, c):
            if (r < 0 or c < 0 or r >= rows or c >= cols or
                grid[r][c] == "0" or (r, c) in visited):
                return
            visited.add((r, c))
            dfs(r+1, c)
            dfs(r-1, c)
            dfs(r, c+1)
            dfs(r, c-1)

        islands = 0
        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == "1" and (r, c) not in visited:
                    dfs(r, c)
                    islands += 1
        return islands


BFS Solution

from collections import deque

class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        if not grid:
            return 0

        rows, cols = len(grid), len(grid[0])
        islands = 0

        def bfs(r, c):
            q = deque()
            q.append((r, c))
            grid[r][c] = "0"
            while q:
                i, j = q.popleft()
                for x, y in [(1,0), (-1,0), (0,1), (0,-1)]:
                    nr, nc = i+x, j+y
                    if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == "1":
                        grid[nr][nc] = "0"
                        q.append((nr, nc))

        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == "1":
                    bfs(r, c)
                    islands += 1
        return islands


```

Surrounded Regions

```python

```

Clone Graph

```python

```
Evaluate Division

```python

```
Course Schedule

```python

```
Course Schedule II

```python

```

**Graph BFS**

Snakes and Ladders

```python

```

Minimum Genetic Mutation

```python

```
Word Ladder

```python

```