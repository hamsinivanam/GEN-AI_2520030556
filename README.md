# Week 8 – Generative AI Programming Practical

## Project Title
**Implement Scaled Dot-Product Attention and Multi-Head Attention from Scratch Using PyTorch**

## 1. Aim
To implement Scaled Dot-Product Attention and Multi-Head Attention using PyTorch and understand how attention mechanisms work in Transformer-based models.

## 2. Software Requirements
- Python
- Visual Studio Code
- PyTorch

## 3. Libraries Used
- `torch` – For tensor operations and mathematical calculations.
- `math` – For mathematical functions such as square root.
- `torch.nn` – For creating neural network layers.

## 4. Project Structure

```text
week8/
├── main.py
├── requirements.txt
└── README.md
```

## 5. Implementation Steps
1. Create a project folder named `week8`.
2. Create a Python file named `main.py`.
3. Import the required libraries.
4. Implement the Scaled Dot-Product Attention function.
5. Create Query, Key and Value tensors.
6. Apply attention calculations using matrix multiplication.
7. Implement Multi-Head Attention using a PyTorch class.
8. Split Query, Key and Value into multiple attention heads.
9. Combine the attention heads and generate the final output.
10. Execute the program and observe the results.

## 6. Installation

Install the required library using:

```bash
pip install -r requirements.txt
```

The `requirements.txt` file should contain:

```text
torch
```

## 7. Execution

Run the Python program using:

```bash
python main.py
```

## 8. Concepts Used

### Scaled Dot-Product Attention
- Calculates similarity between Query and Key.
- Scales the attention scores.
- Applies Softmax to generate attention weights.
- Multiplies attention weights with Value to generate the output.

### Multi-Head Attention
- Uses multiple attention heads.
- Transforms input into Query, Key and Value.
- Splits the input into multiple heads.
- Calculates attention independently for each head.
- Combines all heads to generate the final output.

## 9. Expected Output

**Scaled Dot-Product Attention:**
- Query Shape: `[1, 3, 4]`
- Key Shape: `[1, 3, 4]`
- Value Shape: `[1, 3, 4]`
- Output Shape: `[1, 3, 4]`

**Multi-Head Attention:**
- Input Shape: `[1, 3, 8]`
- Number of Heads: `2`
- Attention Weights Shape: `[1, 2, 3, 3]`
- Output Shape: `[1, 3, 8]`

The attention values themselves may differ between runs because the program uses randomly generated tensors.

## 10. Conclusion
Successfully implemented Scaled Dot-Product Attention and Multi-Head Attention using PyTorch. Understood how Query, Key and Value are used to calculate attention weights and how multiple attention heads capture different relationships in input data. This practical demonstrates the basic attention mechanism used in Transformer-based Generative AI models.
