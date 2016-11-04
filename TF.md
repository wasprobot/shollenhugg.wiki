Tensor = The data that flows through the system.
Softmax = A type of regression. If you want to assign probabilities to an object being one of several different things, softmax is the thing to do, because softmax gives us a list of values between 0 and 1 that add up to 1.
  y = softmax(W.x + b)
Cross-entropy = A measurement of how inefficient our predictions are for describing the truth.


**Question**
**In LSTMs: Can the contents of the nodes dynamically change with data? E.g., can the network's form change, while parsing a sentence, based on the sentence structure?**