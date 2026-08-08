# "Which model is best?" is the least interesting question

The word **"best"** is doing a lot of hidden work in that question, and unpacking it is the whole answer.

## Best is an average, and your slice isn't in it

Best is a ranking. Rankings are relative and they are averages. A model can top every leaderboard by being excellent across a thousand kinds of task while being mediocre at the narrow slice you actually sell. Nobody benchmarks "writes packaging copy that survives a founder's taste." Your slice is not in the average.

## Best and good enough are different questions

A ranking tells you nothing about sufficiency. Suppose the best model in the world gets your task right eight times in ten. It is still the best. It is also probably unshippable, because those two failures go out to customers under your name. Best and good enough are separate questions, and only one of them is answerable by a leaderboard.

## You aren't testing a model, you're testing a system

You are testing your prompt, your context, whatever you retrieve, the order you feed it in, the tool calls. The model is one component and usually not the broken one. When output is bad, the frontier model is rarely the cause. So knowing it is the best tells you almost nothing about why your thing is failing.

## The model does not sit still

Versions get updated and deprecated. Behaviour shifts under you without a changelog entry that means anything to your use case. Without a fixed set of examples you have no way to notice the day it starts doing something subtly different.

## There is a money argument

The best model is the expensive one. The only way to ever move off it is to prove that something cheaper clears your bar — and you cannot prove that without a bar. Teams with no evals stay locked to the priciest option forever, paying frontier rates for work a smaller model would have done fine.

## Commoditisation flips the argument

If everyone can call the same best model, then the model is not what separates you from anyone. What separates you is knowing precisely where your system fails, and fixing it faster than the person guessing. The eval set is the thing your competitor cannot copy, because it is built from your users hitting your product.

---

> The leaderboard answers **which model**, and that has become the least interesting question. Your eval answers **whether this works for me**, and that is the one nobody else can answer for you.
