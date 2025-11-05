import streamlit as st
from collections import deque

st.title("Autonomous Vehicle Navigation System")
st.write("Simulation of path planning with obstacle detection")

road_map = {
    'Start': ['A', 'B'],
    'A': ['Start', 'C'],
    'B': ['Start', 'D', 'E'],
    'C': ['A', 'F'],
    'D': ['B', 'Obstacle'],
    'E': ['B', 'F'],
    'F': ['C', 'E', 'Goal']
}

def bfs(start, goal):
    visited = set()
    queue = deque([[start]])

    while queue:
        path = queue.popleft()
        node = path[-1]

        if node == "Obstacle":
            st.warning("🚧 Obstacle detected ahead! Changing route...")
            continue
        
        if node == goal:
            st.success(f"✅ Safe path found: {' → '.join(path)}")
            return

        if node not in visited:
            visited.add(node)
            for neighbor in road_map[node]:
                new_path = list(path)
                new_path.append(neighbor)
                queue.append(new_path)

st.button("Start Navigation", on_click=lambda: bfs("Start", "Goal"))