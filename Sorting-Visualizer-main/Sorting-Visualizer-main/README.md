# Sorting Visualizer

An interactive web-based tool that visualizes 6 sorting algorithms in real-time with animated bar charts.

## Algorithms Included

- Bubble Sort
- Merge Sort
- Selection Sort
- Quick Sort
- Insertion Sort
- Heap Sort

## Features

- **Size Control**: Adjust array size (1-100 elements)
- **Speed Control**: Control animation speed
- **New Array**: Generate random unsorted arrays
- **Stop Button**: Interrupt sorting at any time
- **Color Visualization**: 
  - Cyan: Comparing, Yellow: Examining, Orange/Pink: Swapping, Green: Sorted

## Project Structure

```
├── index.html              # Main UI
├── style.css               # Styling (dark theme)
├── sorting.js              # Core logic & event handlers
└── algorithms/
    ├── bubbleSort.js
    ├── mergeSort.js
    ├── selectionSort.js
    ├── quickSort.js
    ├── insertionSort.js
    └── heapSort.js
```

## How to Use

1. Open `index.html` in a web browser
2. Use "Size" slider to adjust number of elements
3. Use "Speed" slider to control animation speed
4. Click "New Array" to generate a new random array
5. Click any sorting algorithm button to visualize it
6. Click "Stop Sorting" to halt the operation

## Technologies

- HTML5, CSS3, JavaScript (ES6+)
- Async/await for animations
- DOM manipulation for real-time visualization
- Bootstrap 4 for responsive design

## Source Code

https://github.com/AdityaPrakash-26/Sorting-Visualizer-v2
