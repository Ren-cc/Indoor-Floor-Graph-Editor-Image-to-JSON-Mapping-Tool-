# Indoor Floor Graph Editor (Image-to-JSON Mapping Tool)

A lightweight web-based tool for creating indoor navigation graphs from floor plan images.

This tool allows you to load a building floor image (PNG/SVG), place nodes, connect them with edges, and export the resulting graph as JSON for use in indoor routing systems (e.g., Android apps).

---

## Features

- Load floor plan images
- Click-to-place nodes with exact pixel coordinates
- Connect nodes with weighted edges (auto distance calculation)
- Split edges by inserting intermediate nodes
- Join two edges into a single edge
- Accessibility-aware edges (accessible / non-accessible)
- Real-time graph visualization
- Export graph to JSON
- Import existing JSON graphs
- Zoom and pan for precise placement

---

## Data Model Compatibility

The exported JSON is designed to align with the following models:

- IndoorNode
- IndoorEdge
- IndoorFloorGraph

---

## Example JSON Output

```
{
  "buildingCode": "H",
  "floor": 1,
  "imageWidth": 1000,
  "imageHeight": 800,
  "nodes": [
    {
      "id": "H-1-H1",
      "label": "Hallway Junction 1",
      "x": 500,
      "y": 400,
      "type": "HALLWAY",
      "floor": 1,
      "buildingCode": "H",
      "description": null
    }
  ],
  "edges": [
    {
      "fromId": "H-1-H1",
      "toId": "H-1-H2",
      "weight": 150.0,
      "isAccessible": true
    }
  ]
}
```

---

## How to Use

1. Open the HTML file in your browser  
2. Upload a floor plan image  
3. Enter building code and floor number  
4. Use "Add Node Mode" to place nodes  
5. Select two nodes and connect them  
6. Use:
   - "Split Edge Mode" to insert nodes on edges  
   - "Join Edges" to simplify paths  
7. Export JSON when finished  

---

## Recommended Workflow

1. Add hallway junction nodes first  
2. Connect the main hallway graph  
3. Add rooms and points of interest  
4. Connect rooms to nearby hallway nodes  
5. Add vertical connectors (stairs, elevators, ramps)  
6. Mark accessibility correctly  
7. Validate connectivity before exporting  

---

## Accessibility Notes

- Set isAccessible = false for:
  - staircases
  - escalators  

- Keep isAccessible = true for:
  - elevators
  - ramps
  - hallways  

### Important Rule

Ensure that all vertical connectors (stairs, elevators, escalators, ramps) use the SAME NODE ID across floors.

Example:
- H-1-ELEV1  
- H-2-ELEV1  
- H-8-ELEV1  

This is required so the pathfinding system can correctly connect floors.

---

## Tech Stack

- HTML  
- CSS  
- Vanilla JavaScript  

---
