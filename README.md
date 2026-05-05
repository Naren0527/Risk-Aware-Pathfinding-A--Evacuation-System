🚨 AI-Based Smart Emergency Evacuation System

A* Pathfinding with Risk-Aware Heuristics

📌 Overview

This project presents an intelligent evacuation system that computes safe and efficient paths during emergency situations using the A* algorithm enhanced with a custom risk heuristic.

Unlike traditional shortest-path systems, this model prioritizes safety over distance by dynamically avoiding high-risk areas such as obstacles or hazardous zones.

🎯 Objective

To design a system that determines optimal evacuation routes
To incorporate risk-aware decision-making into pathfinding
To simulate real-time adaptation to changing environments

🧠 Key Concept

This system is based on principles from Artificial Intelligence, specifically heuristic search.

The algorithm evaluates each possible path using:

Distance cost (g) → cost from start node
Heuristic cost (h) → estimated cost to goal
Risk cost (r) → additional penalty for unsafe nodes

👉 Final cost function:

f(n) = g(n) + h(n) + r(n)

⚙️ Features

🟢 Grid-based environment representation
🟢 Start and goal node visualization
🟢 Real-time A* pathfinding
🟢 Risk-aware node evaluation
🟢 Dynamic obstacle handling
🟢 Safer path prioritization over shortest path

🖥️ How It Works

The environment is modeled as a grid of nodes
The A* algorithm explores nodes based on minimum cost
Risk values are assigned to dangerous or blocked areas
The algorithm dynamically updates and selects the safest path
The final path is visualized once the goal is reached

📊 Applications

Emergency evacuation systems in buildings
Disaster management simulations
Smart city infrastructure
Robotics and autonomous navigation


⚠️ Note

This project demonstrates AI-based heuristic search and does not use machine learning or neural networks. It focuses on intelligent decision-making using algorithmic approaches.

🚀 Future Improvements

Integration with real-time sensor data
Multi-agent evacuation simulation
Machine learning-based risk prediction
3D environment support


💬 Final Note

This project showcases how combining classical algorithms with intelligent heuristics can significantly improve safety and efficiency in emergency evacuation scenarios.
