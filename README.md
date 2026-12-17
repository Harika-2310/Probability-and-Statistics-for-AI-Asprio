# Day 01: Basics of Probability and Statistics

## 1. Introduction

Probability and Statistics are important mathematical foundations for Artificial Intelligence and Machine Learning.

They help AI engineers understand data, identify patterns, handle uncertainty, and make predictions.

- **Probability:** Measures how likely an event is to happen.
- **Statistics:** Helps us collect, organize, analyze, and interpret data.

## 2. Basic Concepts of Probability

### What is Probability?

Probability is the measure of the possibility of an event occurring.

**Formula:**

Probability = Number of Favorable Outcomes / Total Number of Possible Outcomes

Mathematically:

P(A) = Favorable Outcomes / Total Outcomes

### Example: Tossing a Coin

When we toss a fair coin, there are two possible outcomes:

- Heads
- Tails

Probability of getting Heads:

P(Heads) = 1/2 = 0.5 = 50%

Probability of getting Tails:

P(Tails) = 1/2 = 0.5 = 50%

### Important Terms

- **Experiment:** An action that produces an outcome, such as tossing a coin.
- **Sample Space:** The set of all possible outcomes.
- **Event:** A specific outcome or group of outcomes.
- **Outcome:** A possible result of an experiment.

## 3. Types of Events

1. **Independent Events:** One event does not affect the probability of another event.
   - Example: Tossing a coin twice.

2. **Dependent Events:** One event affects the probability of another event.
   - Example: Selecting two cards from a deck without replacement.

3. **Mutually Exclusive Events:** Two events cannot happen at the same time.
   - Example: Getting Heads and Tails in one coin toss.

## 4. Basic Concepts of Statistics

Statistics helps us understand and summarize datasets.

### 1. Mean

Mean is the average of all values.

Formula:

Mean = Sum of all values / Number of values

Example:

Data = [10, 20, 30, 40, 50]

Mean = 150 / 5 = 30

### 2. Median

Median is the middle value when data is arranged in ascending or descending order.

Example:

Data = [10, 20, 30, 40, 50]

Median = 30

### 3. Mode

Mode is the value that appears most frequently in a dataset.

Example:

Data = [10, 20, 20, 30, 40]

Mode = 20

### 4. Range

Range is the difference between the maximum and minimum values.

Formula:

Range = Maximum Value - Minimum Value

Example:

Range = 50 - 10 = 40

## 5. Python Implementation

We can calculate basic statistical measures using Python.

```python
import statistics

data = [10, 20, 20, 30, 40, 50]

mean = statistics.mean(data)
median = statistics.median(data)
mode = statistics.mode(data)

data_range = max(data) - min(data)

print("Mean:", mean)
print("Median:", median)
print("Mode:", mode)
print("Range:", data_range)
```

### Output

```text
Mean: 28.33
Median: 25.0
Mode: 20
Range: 40
```

## 6. Why Are These Concepts Important in AI?

| Concept | Application in AI/ML |
|---|---|
| Probability | Predicting the likelihood of outcomes |
| Mean | Understanding average data values |
| Median | Handling skewed data and outliers |
| Mode | Identifying the most frequent category |
| Range | Understanding data spread |

## 7. Key Takeaways

- Probability helps AI systems deal with uncertainty.
- Statistics helps us understand and analyze datasets.
- Mean, Median, and Mode are basic measures of central tendency.
- Python makes statistical calculations easier.
- These concepts form the foundation for Machine Learning algorithms.

## 8. Next Topics

- Conditional Probability
- Bayes' Theorem
- Random Variables
- Probability Distributions
- Variance and Standard Deviation

---

**Learning Progress:** Day 01 Completed

**Goal:** Building strong mathematical foundations for an AI Engineer role.
