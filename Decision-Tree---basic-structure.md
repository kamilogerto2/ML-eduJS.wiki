In this section I will show how simply you can create basic decision tree structure elements and after that - how you can use it.

### Leaf
The smallest object in decision tree is leaf- it provides you specific classes. To create leaf do as follows:
```
const predictions = [{'Orange': 0.5}, {'Apple': 0.5}];
const leaf = new Leaf(predictions);
```
Not easy? We created new Leaf with corresponding predictions. What does it mean? When our decision tree comes to these leaf - it mean that our set of data shows to Orange with probability 50% and Apple with probability 50%. That's all. Leaf doesn't have special logic - it's not necessary.

### Node
More complicated than Leafs are Nodes. Node is the place where our data should be divided into subsets - two (binary tree) or more. In each of the decision tree Nodes should provide to Leafs at the end. Lets assume that we have some kind of data:
```
const learningData = [
    ['Green', 'Sweet', 'Apple'],
    ['Orange', 'Bitter', 'Grappe'],
];
```
In our data, two first columns are features and last column - label (class which is expected to recognize).

**IMPORTANT: Label (class) need to be always in the last column.**

Now we can create our node which has specific data:
```
const node = new Node(learningData);
```
Why we need to feed data into the Node? Because in the process of learning node need to be divided in the base of them.

Now we can create simple Leafs in our Node. To do this we need to:
```
const label = 'Orange';
const predictions = [{'Grappe': 1}];
node.addLeaf(predictions, label);
```
To add new leaf to Node we need to provide predictions (look for the Leaf creation) and label. Label is some kind of criteria for node. Lets assume that we want to divide our set with feature 'color'. So, we have leafs with labels 'Orange' and 'Green';

To add information which feature we choose to divide we can do it as follows:
```
node.defineQuestion('color');
```

### Tree
Now we have all information that's needed to implement full decision tree. It's not comfortable to do it manually but there is another way - learning algorithm or read them from JSON file.

To create decision tree we will use elements which we provide earlier:
```
//define feature labels
const labels = {
    color: {
        type: 'string',
        order: 0
    },
    taste: {
        type: 'numeric',
        order: 1
    }
};
const tree = new Tree(node, labels, 'CART');
```
To create tree we need to provide init node (which can have another nodes etc...), labels which determines features in out training data and type. There are three supported types - CART, ID3 and C4.5. To provide new one - you should write own simple classification algorithm.

Lables definition consists of type and order. Type determine which type represent out feature data (numeric or string). Order determines which column in our data set is responsible for that feature.

Full example how to create Tree you can find [here](examples/structure.js)

