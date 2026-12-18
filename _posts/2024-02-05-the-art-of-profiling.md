---
title: The art of profiling
description: How far can we push the optimization of a very simple piece of C++?
---

My co-worker recently posed me a fairly simple problem. He had some fairly simple C++ code.

```cpp
void replace_conditionally(const std::bitset& bitset, std::vector<int> candidates, int replacement_value) {
  if (bitset[i]) {
    candidate[i] = replacement_value;
  }
}
```

He wanted to optimize this code as much as he could. Since this code was so simple, I thought it would be a fun exercise to see how far we could take optimizing this code.

I'm a SWE on a high performance computing team. I have to admit that most of the optimization work that I have done has been inside of Google. I'm unfamiliar with how to use open source stuff.

Let's see what we can do here!
