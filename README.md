# Ex.No.5 – Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

**Name:** BAVYA SRI B  
**Register No.:** 212224230034

## Aim

To solve an engineering problem using multiple prompts and prompt chaining techniques, progressively generating problem requirements, system architecture, algorithms, flowcharts, Python implementation, testing procedures, and documentation using AI tools.

---

## AI Tools Required

- ChatGPT
- Google Gemini
- Python 3
- Google Colab / Visual Studio Code
- Draw.io (for flowchart and architecture diagrams)

---

## Explanation

This experiment demonstrates Prompt Chaining, where a complex engineering problem is divided into smaller sequential tasks. The output generated from one prompt is used as input for the next prompt to develop a complete engineering solution.

The selected engineering problem is an **AI-Based Smart Traffic Management System**.

The system analyses traffic density at road intersections and dynamically adjusts traffic signal durations to reduce congestion and waiting time.

The project is developed using a sequence of prompts, starting from problem identification and progressing towards implementation, testing, and documentation.

## Engineering Problem

### AI-Based Smart Traffic Management System

Traditional traffic signals use fixed timings irrespective of actual traffic density. This results in unnecessary waiting time, congestion, and inefficient road utilisation.

The proposed system uses traffic density information to determine appropriate signal timings.

### Objectives

- Monitor traffic density at intersections.
- Identify roads with high traffic congestion.
- Dynamically allocate green signal duration.
- Reduce unnecessary vehicle waiting time.
- Improve traffic flow.
- Generate traffic management insights.

---

# Prompt Chaining Workflow

```text
Engineering Problem
        |
        v
Requirement Analysis
        |
        v
System Architecture
        |
        v
Algorithm Design
        |
        v
Flowchart Generation
        |
        v
Python Code Generation
        |
        v
Testing and Validation
        |
        v
Documentation
        |
        v
Final Smart Traffic System
```

---

## 1. Problem Identification

### Prompt 1

```text
Act as an experienced AI and software engineer.

Identify a real-world traffic management problem
that can be solved using an AI-based Smart Traffic
Management System.

Explain:
1. Existing problems.
2. Limitations of traditional traffic signals.
3. Proposed AI-based solution.
4. Expected benefits.
5. Project scope.

Present the answer in a structured format.
```

### Expected Output

The conventional traffic signal system uses predefined timing schedules. It cannot efficiently adapt to changing traffic density.

An AI-assisted traffic management system can analyse traffic information and allocate signal durations dynamically.

The proposed solution improves traffic flow, reduces congestion, and minimises waiting time.

---

## 2. Requirement Analysis

### Prompt 2

```text
Based on the identified Smart Traffic Management
problem, act as a system analyst.

Generate the requirements for the project.

Include:
1. Functional requirements.
2. Non-functional requirements.
3. Hardware requirements.
4. Software requirements.
5. Input and output specifications.
6. System constraints.

Ensure that the requirements are realistic
for a student mini project.
```

### Expected Output

**Functional Requirements**

- Accept vehicle counts from four directions.
- Calculate traffic density.
- Assign signal durations based on traffic.
- Identify the direction with maximum congestion.
- Display the signal timing decisions.

**Non-Functional Requirements**

- Fast processing.
- Reliable signal allocation.
- Easy-to-understand interface.
- Scalable design.
- Accurate traffic information.

**Hardware Requirements**

- Computer or laptop.
- Optional camera or traffic sensor.
- Optional Raspberry Pi for physical implementation.

**Software Requirements**

- Python 3.
- OpenCV (optional for camera-based vehicle detection).
- NumPy.
- Visual Studio Code or Google Colab.

---

## 3. System Architecture

### Prompt 3

```text
Act as a system architect.

Using the requirements generated in the previous
step, design the architecture for an AI-Based
Smart Traffic Management System.

Include:
1. Input acquisition module.
2. Traffic density estimation module.
3. Decision-making module.
4. Signal timing module.
5. Output and monitoring module.

Explain the data flow between the modules.
Provide a simple architecture diagram.
```

### Architecture

```text
+---------------------------+
| Traffic Sensors / Camera |
+---------------------------+
             |
             v
+---------------------------+
| Traffic Data Acquisition  |
+---------------------------+
             |
             v
+---------------------------+
| Density Estimation       |
+---------------------------+
             |
             v
+---------------------------+
| AI Decision Module       |
+---------------------------+
             |
             v
+---------------------------+
| Signal Timing Controller |
+---------------------------+
             |
             v
+---------------------------+
| Traffic Signal Output    |
+---------------------------+
             |
             v
+---------------------------+
| Monitoring and Reports   |
+---------------------------+
```

---

## 4. Algorithm Design

### Prompt 4

```text
Act as an algorithm designer.

Based on the architecture and requirements,
develop an algorithm for dynamic traffic signal
allocation.

The algorithm should:
1. Accept vehicle counts from four directions.
2. Identify the direction with highest traffic.
3. Allocate green signal duration proportionally.
4. Limit green timing to a minimum and maximum.
5. Handle cases where all vehicle counts are zero.
6. Explain the algorithm and its complexity.
```

### Algorithm

1. Start the system.
2. Read the vehicle counts from four directions.
3. Validate that the counts are non-negative.
4. Calculate the total number of vehicles.
5. If all counts are zero, assign a default signal duration.
6. Otherwise, calculate the proportional green time for each direction.
7. Restrict the calculated timing to predefined minimum and maximum values.
8. Identify the direction with the highest traffic density.
9. Display the allocated signal timings.
10. Repeat the process for the next traffic observation.

**Time Complexity:** O(N), where N represents the number of directions.

For four fixed directions, the processing time is effectively constant, O(1).

**Space Complexity:** O(N), for storing vehicle counts and allocated timings.

---

## 5. Flowchart Generation

### Prompt 5

```text
Act as a software design engineer.

Generate a flowchart for the Smart Traffic
Management algorithm.

Include:
Start, input, validation, traffic density
calculation, decision conditions, signal timing
allocation, output, and repeat.

Provide the flowchart using Mermaid syntax.
```

### Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Read vehicle counts]
    B --> C{Counts valid?}
    C -->|No| D[Display invalid input]
    D --> B
    C -->|Yes| E[Calculate total traffic]
    E --> F{Total traffic is zero?}
    F -->|Yes| G[Assign default timings]
    F -->|No| H[Calculate proportional timings]
    H --> I[Apply minimum and maximum limits]
    G --> J[Display signal timings]
    I --> J
    J --> K[Identify highest traffic direction]
    K --> L[Next traffic observation]
    L --> B
```

---

## 6. Python Code Generation

### Prompt 6

```text
Act as an experienced Python developer.

Using the previously generated requirements,
architecture, and algorithm, implement a Smart
Traffic Management System in Python.

Requirements:
1. Accept vehicle counts from four directions.
2. Validate the input.
3. Calculate proportional signal timings.
4. Use a minimum green time of 10 seconds.
5. Use a maximum green time of 60 seconds.
6. Handle zero traffic.
7. Display signal timings and congested direction.
8. Write clean, modular Python code.
```

### Python Implementation

**File: `smart_traffic.py`**

```python
DIRECTIONS = ["North", "South", "East", "West"]

MIN_GREEN = 10
MAX_GREEN = 60
DEFAULT_GREEN = 15


def allocate_signal_times(vehicle_counts):
    if len(vehicle_counts) != 4:
        raise ValueError("Exactly four traffic counts are required")

    if any(count < 0 for count in vehicle_counts):
        raise ValueError("Vehicle counts cannot be negative")

    total = sum(vehicle_counts)

    if total == 0:
        return [DEFAULT_GREEN] * 4

    timings = []

    for count in vehicle_counts:
        duration = (count / total) * MAX_GREEN

        duration = max(MIN_GREEN, min(MAX_GREEN, duration))

        timings.append(round(duration, 2))

    return timings


def main():
    counts = list(map(
        int,
        input("Enter traffic counts (N S E W): ").split()
    ))

    timings = allocate_signal_times(counts)

    print("\nTraffic Signal Allocation")

    for direction, timing in zip(DIRECTIONS, timings):
        print(f"{direction}: {timing} seconds")

    busiest = DIRECTIONS[counts.index(max(counts))]

    print("Highest Traffic Direction:", busiest)


if __name__ == "__main__":
    main()
```

---

## 7. Testing and Validation

### Prompt 7

```text
Act as a software testing engineer.

Analyse the generated Smart Traffic Management
Python implementation.

Generate test cases for:
1. Normal traffic conditions.
2. High traffic in one direction.
3. Zero traffic.
4. Invalid negative values.
5. Incorrect number of directions.
6. Equal traffic density.

Identify possible bugs and recommend corrections.

Generate Python unit tests using unittest.
```

### Unit Test Implementation

**File: `test_smart_traffic.py`**

```python
import unittest

from smart_traffic import allocate_signal_times


class TestSmartTraffic(unittest.TestCase):

    def test_normal_traffic(self):
        result = allocate_signal_times([10, 20, 30, 40])
        self.assertEqual(len(result), 4)

    def test_zero_traffic(self):
        result = allocate_signal_times([0, 0, 0, 0])
        self.assertEqual(result, [15, 15, 15, 15])

    def test_negative_values(self):
        with self.assertRaises(ValueError):
            allocate_signal_times([10, -2, 30, 40])

    def test_wrong_input_length(self):
        with self.assertRaises(ValueError):
            allocate_signal_times([10, 20, 30])

    def test_equal_traffic(self):
        result = allocate_signal_times([20, 20, 20, 20])
        self.assertEqual(result, [15, 15, 15, 15])


if __name__ == "__main__":
    unittest.main()
```

### Execute Tests

```bash
python -m unittest test_smart_traffic.py
```

---

## 8. Documentation Generation

### Prompt 8

```text
Act as a technical documentation engineer.

Using the previously generated requirements,
architecture, algorithm, implementation, and
testing results, create project documentation.

Include:
1. Project overview.
2. Problem statement.
3. Objectives.
4. System architecture.
5. Technologies used.
6. Algorithm.
7. Implementation details.
8. Testing.
9. Limitations.
10. Future enhancements.
```

### Documentation Output

The Smart Traffic Management System is a traffic signal allocation prototype that uses vehicle counts to calculate proportional green signal timings.

It demonstrates how prompt chaining can transform a broad engineering problem into a structured software solution through multiple AI-assisted stages.

---

## 9. Comparing Prompting Techniques

The experiment compares a single detailed prompt with sequential prompt chaining.

| Criteria | Single Prompt | Prompt Chaining |
|---|---|---|
| Problem Analysis | Combined with other tasks | Dedicated step |
| Requirement Definition | May be brief | Explicitly generated |
| Architecture | Generated simultaneously | Based on requirements |
| Algorithm | May miss constraints | Based on architecture |
| Code Generation | Generated in one response | Based on previous outputs |
| Testing | May be incomplete | Separate validation stage |
| Documentation | Often generic | Uses complete project context |
| Refinement | Difficult to isolate | Individual stages can be improved |

Prompt chaining breaks complex work into smaller tasks and allows intermediate outputs to guide subsequent stages, making errors easier to identify and corrections easier to apply. <Cite refs={["turn244483search1","turn244483search2"]}/>

---

## 10. Code Quality Analysis

| Attribute | Evaluation |
|---|---|
| Correctness | Verified using test cases |
| Readability | Modular functions and clear naming |
| Maintainability | Signal allocation separated into a function |
| Robustness | Validates traffic counts and input length |
| Efficiency | Processes four directions in linear time |
| Testability | Unit tests cover common scenarios |
| Scalability | Can be extended to more intersections |

### Limitations

- Uses manually provided vehicle counts.
- Does not perform actual camera-based vehicle detection.
- Does not include real traffic signal hardware.
- Timing calculations are a prototype and require traffic engineering validation before real-world deployment.
- Independent signal allocation may not optimise coordination across multiple intersections.

---

## 11. Future Enhancements

- Integrate real-time vehicle detection using OpenCV.
- Use YOLO for vehicle counting.
- Integrate IoT sensors.
- Develop a dashboard for traffic monitoring.
- Implement reinforcement learning for adaptive traffic control.
- Coordinate signal timings across multiple intersections.
- Include emergency vehicle priority.

---

## 12. Project Structure

```text
Ex.No.5/
│
├── README.md
├── smart_traffic.py
├── test_smart_traffic.py
└── outputs/
    ├── sample_output.txt
    └── test_results.txt
```

---

## Conclusion

This experiment demonstrates how prompt chaining can be applied to engineering problem-solving through the development of an AI-Based Smart Traffic Management System.

The problem is progressively transformed into requirements, architecture, algorithm, flowchart, Python implementation, testing, and documentation using sequential prompts.

The experiment highlights the benefits of structured prompting, including improved organisation, modular development, easier refinement, and systematic validation of AI-generated engineering solutions.

---

## Result

The Smart Traffic Management engineering problem was structured into sequential prompt stages, demonstrating the application of prompt chaining from problem identification to implementation and documentation. The approach provides a systematic method for solving engineering problems using AI-assisted prompt engineering.

