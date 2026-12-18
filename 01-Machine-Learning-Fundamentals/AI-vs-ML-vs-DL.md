# Artificial Intelligence vs Machine Learning vs Deep Learning

**Course:** CampusX – 100 Days of Machine Learning  
**Video:** [AI vs ML vs DL](https://youtu.be/1v3_AQ26jZ0)

---

## 1. What is Intelligence?

Intelligence is the ability to learn, understand, solve problems, recognise patterns and make decisions.

Human intelligence includes:

- Learning from experience.
- Logical thinking.
- Problem-solving.
- Creativity and imagination.
- Decision-making.
- Understanding emotions.

**Example:** You see a dog for the first time and learn to recognise it. Later, you can identify other breeds as dogs. This is an example of learning and pattern recognition.

## 2. What is Artificial Intelligence (AI)?

**Definition:** Artificial Intelligence is a branch of computer science that focuses on creating machines and computer systems capable of performing tasks that normally require human intelligence.

In simple words, AI makes computers capable of performing intelligent tasks.

### Examples of AI

- ChatGPT – Understands and generates text.
- Google Maps – Finds routes.
- Face recognition – Identifies faces in images.
- Voice assistants – Understand voice commands.
- Self-driving cars – Detect objects and make driving decisions.

### Does AI Always Need Machine Learning?

No. AI can also work using predefined rules, logic and instructions.

**Example: Chess program**

A simple chess program can follow predefined chess rules and use search algorithms to decide its next move. It does not necessarily learn from data.

**Remember:** AI is the broader field. Machine Learning is one approach used to build AI systems.

---

## 3. History of Artificial Intelligence

### Alan Turing

Alan Turing was a British mathematician and computer scientist who made important contributions to computing and AI.

He introduced an idea for evaluating whether a machine could demonstrate intelligent behaviour through conversation.

### Turing Test (1950)

The Turing Test was proposed by Alan Turing in 1950.

In this test:

1. A human evaluator communicates with a human and a machine.
2. The evaluator does not know which participant is the machine.
3. If the evaluator cannot reliably distinguish the machine from the human through their conversations, the machine demonstrates human-like conversational behaviour in that test.

### Dartmouth Conference (1956)

The Dartmouth Summer Research Project on Artificial Intelligence took place in 1956.

It is widely associated with the formal beginning of AI as a research field.

**John McCarthy** is credited with introducing the term Artificial Intelligence.

---

## 4. Symbolic AI (Rule-Based AI)

### Definition

Symbolic AI is an approach in which machines use predefined rules, symbols and logical reasoning to solve problems.

In simple words, humans write the rules, and computers follow them.

### Example: Fever Detection

```python
temperature = 101

if temperature > 100:
    print("Fever")
else:
    print("Normal")
```

**Output:**
```text
Fever
```

The computer does not learn from previous examples. It simply follows the instructions written by the programmer.

### How Symbolic AI Works

1. Human experts define rules.
2. Rules are stored in the system.
3. The system receives input.
4. It applies the rules.
5. It generates an output.

### Components of Symbolic AI

**1. Knowledge Base**

Stores facts and predefined rules about a particular subject.

Example:
- If the temperature is high, fever may be present.
- Certain combinations of symptoms may require further investigation.

**2. Inference Engine**

Applies logical rules to the knowledge base to reach a conclusion.

### Advantages

- Rules are easy to understand.
- Decisions can be explained.
- Works well for clearly defined problems.
- Does not always require large datasets.

### Limitations

- Difficult to write rules for every possible situation.
- Requires humans to define and maintain rules.
- Cannot easily adapt to new situations.
- Can struggle with complex images, speech and natural language.

---

## 5. Expert Systems

### Definition

An Expert System is an AI program designed to solve specific problems using knowledge and rules provided by human experts.

It attempts to imitate the decision-making ability of a human specialist in a particular domain.

### Example: Medical Expert System

A medical expert system can use predefined medical knowledge and rules to assist in analysing symptoms.

### Main Components

1. **Knowledge Base:** Stores facts and expert rules.
2. **Inference Engine:** Applies rules to reach conclusions.
3. **User Interface:** Allows users to interact with the system.

### Working

User enters symptoms.

↓

System checks its knowledge base.

↓

Inference engine applies rules.

↓

System provides a recommendation.

### Limitations of Expert Systems

- Rules must be written manually.
- Maintaining many rules is difficult.
- They struggle with uncertain information.
- They cannot easily learn or adapt to new situations.
- They are generally limited to specific problem domains.

These limitations increased the importance of approaches that could learn patterns from data.

---

## 6. Why Did We Need Machine Learning?

Consider identifying dogs in photographs.

Using rule-based AI, we might write:

- A dog has four legs.
- A dog has two ears.
- A dog has a tail.
- A dog has a nose.

But this creates problems:

- Some dogs may be sitting or lying down.
- Some body parts may not be visible.
- Different breeds look different.
- Lighting and camera angles change.
- Background objects can create confusion.

Writing rules for every possible image is extremely difficult.

**Conclusion:** Instead of manually writing every rule, we can provide examples and allow a computer to learn patterns.

This leads us to Machine Learning.

---

## 7. What is Machine Learning (ML)?

### Definition

Machine Learning is a subset of Artificial Intelligence that allows computers to learn patterns from data and improve their performance on a task without manually programming every rule.

In simple words, we provide data, and the algorithm learns useful patterns from it.

### Example: Dog Image Recognition

Suppose we want to build a dog recognition system.

**Using Symbolic AI:**
- Write rules about ears, legs, tails and shapes.
- Try to cover different dog breeds.
- Manually handle many possible situations.

**Using Machine Learning:**
- Collect thousands of dog images.
- Collect images of other animals.
- Provide appropriate labels.
- Train an ML algorithm.
- The model learns patterns that help distinguish dogs from other objects.

Now provide a new image. The trained model predicts whether it contains a dog.

### How Machine Learning Works

1. Collect data.
2. Prepare and clean the data.
3. Select a suitable algorithm.
4. Train the model.
5. Evaluate the model.
6. Use it to make predictions.

### Important Terms

| Term | Meaning |
|---|---|
| Dataset | Collection of data |
| Algorithm | Procedure used to learn patterns |
| Model | Trained result that can make predictions |
| Training | Process of learning from data |
| Prediction | Output generated by a trained model |

---

## 8. Symbolic AI vs Machine Learning

| Symbolic AI | Machine Learning |
|---|---|
| Uses predefined rules. | Learns patterns from data. |
| Humans write the rules. | Algorithm learns from examples. |
| Does not necessarily learn from experience. | Learns during training. |
| Useful for fixed logical problems. | Useful for complex pattern recognition. |
| Difficult to cover every possible situation manually. | Can generalise to new examples. |

### Simple Example

**Symbolic AI:**

If temperature is greater than 100, print Fever.

**Machine Learning:**

Provide historical patient data and let a model learn patterns associated with fever.

---

## 9. What is Deep Learning (DL)?

### Definition

Deep Learning is a specialised subset of Machine Learning that uses artificial neural networks with multiple layers to learn complex patterns from data.

In simple words, Deep Learning allows computers to learn complicated patterns using multiple layers of artificial neurons.

### Why Is It Called Deep Learning?

Because it uses neural networks containing multiple layers.

These layers progressively learn different levels of information from the input.

### What is an Artificial Neural Network (ANN)?

An Artificial Neural Network is a computational model inspired by some aspects of biological neural networks.

It consists of interconnected artificial neurons that process information.

### Basic Structure of a Neural Network

**1. Input Layer**

Receives input data.

Example: Image pixels.

**2. Hidden Layers**

Process information and learn patterns.

**3. Output Layer**

Produces the final result.

Example: Dog or Cat.

### Simple Flow

Input Layer → Hidden Layers → Output Layer

### Example: Cat and Dog Recognition

When an image is provided to a Deep Learning model:

- Early layers may learn edges.
- Intermediate layers may learn shapes and textures.
- Deeper layers may learn more complex structures.
- The output layer predicts Cat or Dog.

This is a simplified example of hierarchical feature learning.

---

## 10. Why Do We Need Deep Learning?

Traditional Machine Learning often requires Feature Engineering.

### What is Feature Engineering?

Feature Engineering is the process of selecting, creating or transforming useful input variables so that a Machine Learning algorithm can learn effectively.

### Example: Student Placement Prediction

Suppose we want to predict whether a student will get placed.

We select features such as:

- CGPA.
- DSA skills.
- Communication skills.
- Internship experience.
- Projects.

These selected variables become inputs for the ML model.

This process involves Feature Engineering.

### How Deep Learning Helps

Deep Learning models can automatically learn useful features from raw or less-processed data.

Examples:

- Images for image recognition.
- Audio signals for speech recognition.
- Text for language processing.

**Important:** Deep Learning still requires suitable data preparation and preprocessing. It does not mean that no human work is required.

---

## 11. Machine Learning vs Deep Learning

| Machine Learning | Deep Learning |
|---|---|
| Broad field of learning algorithms. | Subset of Machine Learning. |
| Often requires manual feature engineering. | Can automatically learn features. |
| Many algorithms work with smaller datasets. | Often benefits from large datasets. |
| Many algorithms run efficiently on CPUs. | Complex models often benefit from GPUs. |
| Examples: Decision Trees, SVM, Linear Regression. | Examples: Deep Neural Networks, CNNs, Transformers. |

---

## 12. Applications of Deep Learning

### A. Image Recognition

Used to identify objects in photographs.

Examples:
- Face recognition.
- Cat and dog classification.
- Object detection.
- Medical image analysis.

### B. Speech Recognition

Converts spoken words into text.

Examples:
- Voice typing.
- Voice assistants.
- Speech-to-text systems.

### C. Natural Language Processing (NLP)

NLP focuses on enabling computers to process and understand human language.

Examples:
- Chatbots.
- Text summarisation.
- Translation.
- Sentiment analysis.

### D. Self-Driving Cars

Deep Learning can help vehicles:
- Detect pedestrians.
- Recognise traffic signs.
- Identify lanes.
- Detect nearby vehicles.

### E. Healthcare

Examples:
- Analysing X-rays.
- Analysing MRI images.
- Identifying suspicious patterns.
- Supporting medical research.

### F. Generative AI

Deep Learning is a major foundation of modern Generative AI.

Examples:
- Text generation.
- Image generation.
- Audio generation.
- Code generation.

---

## 13. Important Deep Learning Technologies

### A. CNN – Convolutional Neural Network

A type of neural network commonly used for image-related tasks.

Applications:
- Image classification.
- Object detection.
- Face recognition.
- Medical image analysis.

### B. RNN – Recurrent Neural Network

A type of neural network designed to process sequential information.

Applications:
- Time-series analysis.
- Speech processing.
- Sequence prediction.

### C. Transformers

Neural network architectures based on attention mechanisms.

They are widely used in modern language models and Generative AI.

Applications:
- ChatGPT-like language models.
- Machine translation.
- Text generation.
- Code generation.

---

## 14. Relationship Between AI, ML and DL

This is one of the most important concepts in this topic.

- Artificial Intelligence is the broadest field.
- Machine Learning is a subset of Artificial Intelligence.
- Deep Learning is a subset of Machine Learning.

### Relationship

**AI ⊃ ML ⊃ DL**

In simple words:

- All Deep Learning is Machine Learning.
- All Machine Learning is part of Artificial Intelligence.
- But not all AI is Machine Learning.
- Not all Machine Learning is Deep Learning.

### Examples

| Technology | Category |
|---|---|
| Rule-based expert system | AI |
| Linear Regression | ML |
| Decision Tree | ML |
| Random Forest | ML |
| Convolutional Neural Network | DL |
| Deep Neural Network | DL |
| Transformer-based language model | DL |

---

## 15. Artificial General Intelligence (AGI)

### Definition

Artificial General Intelligence (AGI) is a hypothetical form of AI that would have broad, flexible intellectual abilities comparable to human intelligence across many different tasks.

Unlike narrow AI, AGI would aim to learn and adapt across a much wider range of domains.

### Narrow AI

Narrow AI is designed to perform specific tasks.

Examples:
- Spam detection.
- Face recognition.
- Recommendation systems.
- Chess-playing programs.

### AGI

AGI would aim to:
- Learn different types of tasks.
- Adapt to new situations.
- Reason across different domains.
- Apply knowledge to unfamiliar problems.

**Important:** AGI remains an open research goal. Today's AI systems should not automatically be considered AGI simply because they can perform many impressive tasks.

---

## 16. Complete Comparison: AI vs ML vs DL

| Feature | AI | ML | DL |
|---|---|---|---|
| Full Form | Artificial Intelligence | Machine Learning | Deep Learning |
| Meaning | Making machines perform intelligent tasks | Learning patterns from data | Learning using deep neural networks |
| Scope | Broadest | Subset of AI | Subset of ML |
| Approach | Rules, search, logic, ML and more | Learning algorithms | Multi-layer neural networks |
| Data Requirement | Depends on approach | Depends on algorithm | Often requires substantial data |
| Example | Expert systems | Random Forest | CNN |

---

## 17. Important Concepts to Remember

1. Intelligence involves learning, reasoning and problem-solving.
2. AI focuses on creating intelligent computer systems.
3. Alan Turing proposed the Turing Test in 1950.
4. The Dartmouth Conference took place in 1956.
5. Symbolic AI uses predefined rules and logic.
6. Expert Systems use a knowledge base and inference engine.
7. Machine Learning learns patterns from data.
8. Deep Learning uses multi-layer neural networks.
9. Feature Engineering means selecting or creating useful input features.
10. CNNs are commonly used for image-related tasks.
11. RNNs are designed for sequential data.
12. Transformers use attention mechanisms.
13. AGI is a hypothetical form of broad, general intelligence.

---

## 19. Quick Revision

### Artificial Intelligence (AI)
- Broad field of computer science.
- Makes machines perform intelligent tasks.
- Can use rules, logic, search or learning.

### Symbolic AI
- Based on predefined rules.
- Uses logical reasoning.
- Example: Rule-based expert systems.

### Machine Learning (ML)
- Subset of AI.
- Learns patterns from data.
- Example: Spam detection using a trained model.

### Deep Learning (DL)
- Subset of ML.
- Uses multiple neural network layers.
- Example: Image recognition using CNNs.

### Final Memory Trick

- **AI:** Making machines perform intelligent tasks.
- **ML:** Machines learn patterns from data.
- **DL:** Machines learn complex patterns using deep neural networks.

**Relationship: AI → ML → DL**